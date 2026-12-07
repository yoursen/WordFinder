# WordFinder: Swift Migration and Monetization Plan

_Analysis of the `WordFinder` .NET MAUI app (v1.4.2, bundle `com.seniuk.wordfinder`) as it is in this repository._

---

## 1. TL;DR

| Question | Answer |
|---|---|
| **Can it be migrated to Swift?** | **Yes. It's straightforward.** The app is small (~3,800 lines of C#/XAML). It uses only standard building blocks (SQLite, key-value preferences, in-app purchases, haptics, audio), and each one has a mature native Swift equivalent. |
| **Estimated effort** | About **3–5 weeks** for one iOS developer to reach feature parity (SwiftUI + StoreKit 2), plus about 1 week of QA and App Store migration work. |
| **Biggest catch** | **Swift is iOS-only.** The app also ships on Google Play. You need to decide what happens to Android (see §3.1). |
| **Must not break** | Existing users' **Pro purchase**, **scores**, and **word progress**. Keep the same bundle ID and product ID, and read the old data on first launch (see §4.5). |
| **Business model** | **A single one-time payment** (the existing Premium purchase). No subscriptions, no consumables. Premium unlocks everything, including all future words and features (see §5.2). |
| **Biggest monetization gap** | Only **one non-consumable** product. It's a good product, but it's shown in 3 low-traffic places, with **no price, no paywall screen, and no analytics**. Hint limits almost never kick in, so there's no friction to make people upgrade. |

---

## 2. What the app is today

### 2.1 Architecture

```
WordFinder/
├── MauiProgram.cs            DI container (all services are singletons)
├── Models/
│   ├── GameModel.cs          Core game loop: next word, toggle letter, hint, reveal, scoring
│   ├── WordFitter.cs         Puts the target word as a connected path in a 5x5 grid,
│   │                         adds "noise" words, fills the rest with random letters (EN/UA alphabets)
│   ├── TableService.cs       Grid shift helpers used by WordFitter
│   ├── GameDatabase.cs       sqlite-net: random word, played/answered flags, scores, counts
│   ├── DbUpdaters/           PRAGMA user_version-based migrations (adds UA tables)
│   ├── GameHintsModel.cs     Free: 20 hints/day, 3/word.  Pro: unlimited/day, 5/word
│   ├── GameTimer.cs          Countdown (2/5/10 min or freeplay) with hint penalty (+5 s)
│   └── GameSettings.cs       Preferences: language, theme, vibrate, click, first-game flag
├── Services/
│   ├── LicenseService.cs     Plugin.InAppBilling: one non-consumable "com.seniuk.wordfinder.premium"
│   ├── TouchFeedbackService  Haptics + click sound
│   └── AwaitableMessageService  UI animations triggered from the model
├── ViewModels/ + Views/      MVVM (CommunityToolkit.Mvvm), 5 pages + 4 popups
├── Platforms/iOS|Android     Sound (AVAudioPlayer / SoundPool), back navigation, Shell renderer
└── Resources/
    ├── Raw/Words.db          Bundled SQLite DB
    ├── Strings/*.resx        en-US + uk-UA
    └── Images, Fonts, Sounds
```

### 2.2 Content (from `Resources/Raw/Words.db`)

| Language | Words | Free | Pro | Categories | Complexity (E/M/H) |
|---|---|---|---|---|---|
| English | 683 | 100 | 583 | 29 | 200 / 283 / 200 |
| Ukrainian | 683 | 100 | 583 | 46 | 188 / 312 / 183 |

Notes:
- `Complexity` and `Category` are stored but **not used for gameplay**. Words are chosen with `ORDER BY RANDOM()`. The category only shows as a label. The README lists category selection as "planned".
- Several Ukrainian categories have only 1–3 words (e.g. "Містика", "Бізнес", "Історія"). That data needs cleanup.

### 2.3 Current monetization

- **Product:** one non-consumable, `com.seniuk.wordfinder.premium`, which unlocks 583 more words and more hints.
- **Where the offer appears:** Settings page, Best Score page, Game Over page. In each place it's a framed text block with a "Buy premium version" button, and it never shows the **price**.
- **No offer in the moments that matter most:** running out of hints mid-word, after a new record, after the 100th free word, or on first launch.
- **Weak upgrade friction:** 20 hints/day is generous because a word allows at most 3 hints. Most players never hit the cap.
- **Purchase errors are ignored:** `catch (Exception) { }` in `BuyPro()`. Nothing is logged and the user sees nothing.
- **Entitlement handling:** stored only in `Preferences` and never re-checked against the store. There's no handling for refunds or Family Sharing.
- **No analytics:** there's no funnel data, so conversion can't be measured or improved today.

---

## 3. Is a Swift migration possible? Yes. Here's how.

### 3.1 First decision: what happens to Android?

| Option | Description | Pros | Cons |
|---|---|---|---|
| **A. Swift (iOS) + keep MAUI (Android)** | Rewrite iOS natively. Freeze or maintain MAUI for Android. | Fastest path to a native iOS experience | Two codebases. Feature drift. |
| **B. Swift (iOS) + Kotlin/Compose (Android)** | Fully native on both platforms | Best UX and store features on both | About 2× the effort. Two codebases. |
| **C. Swift + Kotlin Multiplatform shared core** | Share `WordFitter`, the DB layer, and hint rules in Kotlin. Native UI on each platform. | One copy of the game logic | Extra tooling complexity for a small app |
| **D. Swift + Skip (skip.tools)** | Write SwiftUI and transpile it to Compose for Android | One Swift codebase | Young ecosystem. StoreKit/Billing bridging needs care. |

**Recommendation:** go with **A now and B later**. The game logic is under 700 lines, so duplicating it is cheap. Most App Store revenue for word games comes from iOS, and that's where StoreKit 2, widgets, and Game Center pay off most. Revisit Android when the iOS app shows better conversion.

### 3.2 Technology mapping

| MAUI / .NET | Swift equivalent |
|---|---|
| XAML pages + Shell navigation | **SwiftUI** + `NavigationStack` |
| CommunityToolkit.Mvvm (`ObservableObject`, `[ObservableProperty]`) | **Observation** framework (`@Observable`), iOS 17+ (or `ObservableObject` for iOS 15/16) |
| `Microsoft.Extensions.DependencyInjection` singletons | A simple `AppEnvironment` container, or SwiftUI `@Environment` injection |
| CommunityToolkit.Maui `Popup` | `.sheet`, `.alert`, or custom overlay views |
| `sqlite-net-pcl` | **GRDB.swift** (recommended; works with the existing schema) or SwiftData (requires a migration) |
| `Preferences.Default` | `UserDefaults` / `@AppStorage` |
| `Plugin.InAppBilling` | **StoreKit 2** (`Product`, `Transaction.currentEntitlements`, `Transaction.updates`) |
| `IDispatcherTimer` | `Task` + `ContinuousClock`, or `TimelineView` |
| `HapticFeedback` | `UIImpactFeedbackGenerator` / `.sensoryFeedback` (iOS 17) |
| `AVAudioPlayer` (already used on iOS) | Same, `AVAudioPlayer` |
| `.resx` localization | **String Catalogs** (`Localizable.xcstrings`) |
| `WeakReferenceMessenger` (app suspend/resume) | `@Environment(\.scenePhase)` |
| `AwaitableMessageService` (animation triggers) | `withAnimation`, `PhaseAnimator`, `.keyframeAnimator` |
| FontAwesome glyphs | **SF Symbols** (drop the font) |
| `MauiImage` light/dark PNGs | Asset Catalog with "Any/Dark" appearances |

### 3.3 Proposed Swift project structure

```
WordFinderApp/
├── App/WordFinderApp.swift              @main, environment wiring, scenePhase
├── Core/                                 (pure Swift, unit-testable, no UI)
│   ├── Grid/WordFitter.swift             port of WordFitter + TableService
│   ├── Game/GameEngine.swift             port of GameModel (no UI types)
│   ├── Game/HintPolicy.swift             port of GameHintsModel
│   ├── Game/GameTimer.swift
│   └── Models/ (GameWord, Category, GameScore, Letter, Language, Complexity)
├── Data/
│   ├── WordRepository.swift              GRDB access to GameWords / GameWords_uk_UA
│   ├── ScoreRepository.swift
│   ├── Migrations.swift                  GRDB DatabaseMigrator (replaces DbUpdater)
│   └── LegacyImporter.swift              one-time import of MAUI data (see §4.5)
├── Store/
│   ├── StoreService.swift                StoreKit 2, entitlements, transaction listener
│   └── Paywall/PaywallView.swift
├── Features/
│   ├── Home/  Game/  GameOver/  BestScore/  Settings/  HowToPlay/
├── Resources/ Words.sqlite, Sounds, Assets.xcassets, Localizable.xcstrings
└── Tests/ WordFitterTests, GameEngineTests, HintPolicyTests, StoreKit config file
```

### 3.4 Code sketches

**Entitlements with StoreKit 2 (replaces `LicenseService`)**

```swift
import StoreKit

@MainActor @Observable
final class StoreService {
    static let premiumID = "com.seniuk.wordfinder.premium"   // keep the SAME id
    private(set) var isPro = UserDefaults.standard.bool(forKey: "IsPro")
    private(set) var products: [Product] = []

    init() {
        Task { await listenForTransactions() }
        Task { await refreshEntitlements(); await loadProducts() }
    }

    func loadProducts() async {
        products = (try? await Product.products(for: [Self.premiumID])) ?? []
    }

    func purchase(_ product: Product) async throws {
        switch try await product.purchase() {
        case .success(let verification):
            let tx = try verification.payloadValue
            await tx.finish()
            await refreshEntitlements()
        case .pending, .userCancelled: break
        @unknown default: break
        }
    }

    func restore() async { try? await AppStore.sync(); await refreshEntitlements() }

    func refreshEntitlements() async {
        var pro = false
        for await result in Transaction.currentEntitlements {
            if case .verified(let tx) = result, tx.revocationDate == nil { pro = true }
        }
        isPro = pro
        UserDefaults.standard.set(pro, forKey: "IsPro")
    }

    private func listenForTransactions() async {
        for await result in Transaction.updates {
            if case .verified(let tx) = result { await tx.finish(); await refreshEntitlements() }
        }
    }
}
```

**Random word query with GRDB (parameterized, same schema)**

```swift
func randomUnplayedWord(language: Language, includePro: Bool) throws -> GameWord? {
    try dbQueue.read { db in
        let t = language.wordsTable                  // "GameWords" | "GameWords_uk_UA"
        let proFilter = includePro ? "" : "IsPro = 0 AND"
        return try GameWord.fetchOne(db, sql: """
            SELECT * FROM \(t) WHERE \(proFilter) IsPlayed = 0 ORDER BY RANDOM() LIMIT 1
            """)
    }
}
```

---

## 4. Migration plan

### 4.1 Phases

| Phase | Scope | Estimate |
|---|---|---|
| **0. Prep** | Write unit tests (in C#) that capture `WordFitter` and hint behavior, so the port can be checked against them. Export the DB schema. | 2–3 days |
| **1. Core port** | `WordFitter`, `TableService`, `GameEngine`, `HintPolicy`, `GameTimer` as pure Swift, with tests | 4–5 days |
| **2. Data** | GRDB repositories, migrations, bundled DB copy, legacy importer | 3 days |
| **3. UI** | Home, Game (5×5 grid, animations, haptics, sounds), Game Over, Best Score, Settings, How-To-Play; light/dark | 7–10 days |
| **4. Store** | StoreKit 2 service, paywall, restore, `.storekit` test config, sandbox testing | 3 days |
| **5. Localization** | Convert `.resx` → `.xcstrings` (EN, UK) | 1 day |
| **6. QA and release** | Upgrade testing from MAUI build → Swift build on real devices, TestFlight, phased release | 5 days |

### 4.2 Files to port, by difficulty

| Easy (1:1) | Medium | Rewrite (UI) |
|---|---|---|
| `GameWord`, `GameScore`, `GameWordCategory`, enums, `GameSettings`, `Constants`, `TableService` | `WordFitter` (recursive cursor logic), `GameModel` (async letter toggling), `GameHintsModel`, `GameDatabase`, `DbUpdater` | All `Views/*.xaml`, `CharButtonView`, popups, `CustomShellRenderer`, `Platforms/*` |

### 4.3 Bugs found that should be fixed during the port (not carried over)

1. **`WordFitter.GetRandomDirection`:** `Random.Shared.Next(0, possibleValues.Count - 1)` never picks the **last** allowed direction, because the upper bound is exclusive. Words therefore never bend in one direction.
2. **`WordFitter.UpdateCursorPosition`:** `allowedDirections &= ~allowedDirections;` always sets the mask to `None`. The retry branch can never try another direction. The intent was probably `allowedDirections &= ~direction;`.
3. **`UpdateCursorPosition` start position:** `Random.Shared.Next(0, _gridSize - 1)` never starts a word in the last row or column.
4. **`GameOverViewModel.IsRecord`:** the score is saved **before** `GetBestGameScore` runs, so `Score > BestScore` is never true and the "new record" state never shows.
5. **`ResourceManager.DeployDB`:** ignores its `databaseFileName` argument as the source and always copies `Words.db`. It works only by accident.
6. **`GameDatabase.CountWords`:** loads every row to count it. Use `SELECT COUNT(*)`.
7. **`LicenseService`:** swallows all purchase exceptions and never re-checks the entitlement, so refunds keep Pro forever.
8. **SQL is built with string interpolation** (table suffix, `LIMIT {count}`). The values are internal, so it's not exploitable, but use bound parameters in Swift.
9. `GameHintsModel.Today` uses `Month*100+Day`. It works, but a calendar-day comparison (`Calendar.isDateInToday`) is clearer.

### 4.4 App Store continuity checklist

- Use the **same bundle ID** `com.seniuk.wordfinder` and the same App Store Connect record. Ship it as an *update* (version 2.0), not a new app.
- Use the **same product ID** `com.seniuk.wordfinder.premium`. StoreKit 2 `Transaction.currentEntitlements` returns purchases made through the old plugin automatically, because they're the same App Store transactions.
- Raise the minimum iOS version deliberately. MAUI targets iOS 11; iOS 16 or 17 is a reasonable minimum in 2026 and enables `@Observable`.
- Keep the **App Store rating and reviews**. They carry over with the same app record.

### 4.5 Preserving user data on upgrade

MAUI on iOS stores:
- **Preferences** → `NSUserDefaults.standardUserDefaults` under the same key names: `IsPro`, `Language`, `Theme`, `Vibrate`, `Click`, `IsFirstGame`, `HintsLeftPerDay`, `LastUsedDay`. The Swift app can read these directly.
- **Database** → `FileSystem.AppDataDirectory/Words.db` (the app's `Library` directory on iOS; confirm on a device). It holds `IsPlayed`, `IsAnswered`, and the `GameScore*` tables.

`LegacyImporter` should run once on first launch: if `Library/Words.db` exists, open it with GRDB, copy the scores and answered flags into the new store (or keep using the file as is if the schema is unchanged), then set a `legacyImported` flag. Test this on a device by installing the current App Store build, playing, then installing the Swift build over it.

---

## 5. How to increase in-app purchase conversion

### 5.1 Fix the funnel first (quick wins, low effort)

| # | Change | Why |
|---|---|---|
| 1 | **Show the localized price** on every buy button (`product.displayPrice`) | A buy button with no price hurts conversion. Users are unsure what tapping it does. |
| 2 | **A real paywall screen** instead of an inline text block: a benefits list (✓ 583 more words ✓ unlimited hints ✓ all categories ✓ no ads ✓ all future words and updates, free), a hero image, the price, Restore, Terms/Privacy | Standard practice. Usually raises conversion several-fold over a plain inline button. |
| 3 | **Show the offer at high-intent moments:** <br>• when the player runs out of hints on a word ("Unlock 5 hints per word") <br>• after a **new best score** <br>• at 50% / 80% / 100% of free words answered (progress bar "82 / 100 free words") <br>• when a locked category is tapped (after categories are added, see §6) | Today the offer only appears on screens users rarely visit |
| 4 | **Soft paywall after onboarding** (dismissible) on the 2nd or 3rd session, not the first | Lets users enjoy the game first, then pitches while they're engaged |
| 5 | **Tighten the free tier:** e.g. 5 free hints/day (from 20) and 2 per word (from 3). Keep "always at least 1". | 20/day rarely runs out, so free players never feel a reason to upgrade |
| 6 | **Surface errors and pending states** (Ask to Buy, network) instead of `catch {}` | Fixes silent failures that look like a broken button |
| 7 | **Analytics:** track `paywall_shown(source)`, `purchase_started`, `purchase_succeeded`, `purchase_failed(reason)`, `hints_exhausted`, `free_words_exhausted` (TelemetryDeck, Firebase, or PostHog) | You can't improve what you don't measure |
| 8 | **App Store promoted in-app purchase** for Premium, and **Family Sharing** turned on for it | Free discovery surface on the product page. Family Sharing is a selling point for parents. |

### 5.2 Single payment: one Premium purchase that unlocks everything

The business model stays a **single one-time payment**: the existing non-consumable `com.seniuk.wordfinder.premium`. There are no subscriptions, hint packs or paid word packs. With only one product, revenue grows through **more players buying** and a **price that rises as the app gets bigger**, not through more purchases per player.

**What Premium includes:**

| Free | Premium (one payment) |
|---|---|
| About 200 words per language (see §6.7) | All words, about 2,500 per language at launch, growing to about 5,000 |
| 5 hints/day, 2 per word (at least 1 always) | Unlimited hints/day, 5 per word, plus "easier clue" (§6.6) |
| 3–5 categories, Easy and Medium | All categories and difficulties, 4×4 / 6×6 grids |
| Today's Daily Challenge | Daily Challenge archive |
| Standard theme | All themes and tile skins |
| Ads (only if you add them, see §5.3) | No ads |
| | **All future words, languages and features, at no extra cost** |

The last row is the key promise: "**Buy once, everything forever.**" It answers the main worry people have about a one-time purchase (that it won't be maintained), and it reads well in reviews.

**Pricing:**
- **Show the price on every button**, using `product.displayPrice`.
- **Raise the price as content grows.** For example, $2.99 for the 2.0 launch, $4.99 once there are 2,500+ words, and $5.99–7.99 when more languages arrive. Say so in the paywall ("Price goes up as new words are added; you keep everything you've bought").
- **Run sales with scheduled price changes** in App Store Connect: launch week, holidays, and Ukrainian Independence Day for the UA audience. A "-50%" banner on the paywall works well.
- **Regional pricing:** App Store Connect sets prices for other countries automatically from your base price. Check the Ukraine price separately, because a lower local price may convert much better there.
- **Turn on Family Sharing** for Premium.
- **Existing buyers** keep everything and get a "Founder" badge. That protects reviews.

### 5.3 Rewarded ads (optional, not a payment)

Ads don't conflict with the single-payment model. They earn from players who never buy, and **removing them is one more reason to buy Premium**.

- A **rewarded video for +1 hint or +30 s** in timed modes. It's opt-in only and never interrupts play. Without paid hint packs, this is how free players get extra hints.
- An occasional interstitial between games for free users. Premium removes it.
- Use AdMob or AppLovin MAX with ATT handled properly. Skip ads entirely if you want a premium, ad-free brand. In that case conversion relies on the paywall triggers in §5.1.

---

## 6. New features (grouped by impact on retention and revenue)

### 6.1 Retention: the most important lever

Retention comes first because a player has to come back several times before buying.

| Feature | Description | Monetization link |
|---|---|---|
| **Daily Challenge** | The same 5 words for everyone each day, with a shareable result card ("WordFinder #312 🟩🟩🟨⬜🟩 1:42") | Viral growth. The archive of past days is Premium. |
| **Streaks** | A day streak with a flame icon. Premium includes one "streak freeze" a week. | Premium perk |
| **Category selection** (already "planned" in the README) | Choose Animals, Travel, Sport… The data already has `CategoryId`. | Free: 3–5 categories. Others locked, which gives a natural paywall trigger. |
| **Difficulty selection** | Use the existing, unused `Complexity` column: Easy / Medium / Hard, plus **grid sizes 4×4 / 5×5 / 6×6** | Hard and 6×6 are Pro |
| **Progression and levels** | XP per word, level-ups, unlocking categories by playing (free) or instantly (Pro) | Classic "pay to skip" |
| **Achievements and Game Center** | Leaderboards per mode (2/5/10 min), achievements ("100 words", "No-hint streak 10") | Free engagement that brings players back |
| **Push / local notifications** | "Your daily challenge is ready", "Don't lose your 7-day streak" | Re-engagement |
| **Home Screen and Lock Screen widgets** | Word of the day, streak counter | Daily reminder outside the app |

### 6.2 Gameplay depth

- **New modes:** *Survival* (each correct word adds +10 s), *Zen* (no timer, no score), *Blitz 60 s*, *Multi-word grid* (find 3 hidden words in one grid).
- **Better hints:** "reveal first letter", "highlight one correct tile", "remove 5 wrong tiles". Each costs a different number of hints, so unlimited hints in Premium are worth more.
- **Star rating per word** (no hints = 3★), with replay value for completionists.
- **Swipe-to-select** along the path in addition to tapping. It feels better on iOS and suits the connected-path structure `WordFitter` already builds.
- **Fix the "new record" celebration** (bug #4) and add confetti and haptics. Players who feel good are more receptive to an offer.

### 6.3 Content and learning: a strong niche angle

The game already has **bilingual EN/UA content with descriptions**. That's an opportunity in the language-learning space:

- **Learning mode:** show the word's translation in the other language after solving it, and keep a "My vocabulary" list for review.
- **More languages:** Polish, German, Spanish, French. The schema already supports per-language tables (`_xx_XX`). Each new language is included in Premium at no extra cost, which is a good moment to raise the price.
- **Custom word lists** (already mentioned in the README): teachers or parents type their own words and descriptions and share them by link or QR code. This is a Premium feature. Teachers and parents are a good audience for it.
- **Remote content updates:** ship new words from a CDN or CloudKit instead of bundling them in the app binary. That lets you add new words without an app update and keeps the "everything forever" promise visible. Show a "New words added" banner when content arrives.
- **AI-generated descriptions/hints** (server-side, cached), for richer clues or a "give me an easier description" option. This could be a Premium perk.

### 6.4 Social and virality

- A share card after each game or Daily Challenge (an image with score, mode, and app link).
- **Friend duels:** asynchronous play with the same seeded grid and comparison of times. `WordFitter` needs a seeded RNG for this, which is easy to add in the Swift port.
- Referral reward: both players get 10 hints.

### 6.5 Platform polish (iOS-native wins from the Swift port)

- iCloud sync of progress, scores, and streaks (`NSUbiquitousKeyValueStore` or CloudKit).
- iPad layout, Mac (Designed for iPad / Catalyst), Apple Watch daily-challenge mini-game.
- Dynamic Type, VoiceOver for the grid, and reduced motion.
- App Intents and Shortcuts ("Start a 2-minute game").
- Live Activity for the current streak or daily challenge countdown.

### 6.6 Generating word descriptions (and what the iPhone dictionary can do)

**Can the iPhone's built-in dictionary write the clues?** No. iOS has no public API that returns definition text:

| API | What it does | Useful for |
|---|---|---|
| `UIReferenceLibraryViewController(term:)` | Opens Apple's own dictionary screen for a word. The app can't read what it shows. | A **"Look it up" button** after a word is solved (learning mode) |
| `UIReferenceLibraryViewController.dictionaryHasDefinition(forTerm:)` | Returns only whether the dictionary has the word | **Checking custom word lists**, together with `UITextChecker` for typos |
| `DCSCopyTextDefinition` | Returns definition text, but on **macOS only** | Not available on iOS |

The dictionary content (Oxford and others) is licensed to Apple, so it can't be copied into the app. Dictionary definitions also make poor clues: they often contain the word or its root, and they're written to define, not to be a fair puzzle.

**Recommended ways to get descriptions:**

| Option | When to use | Notes |
|---|---|---|
| **1. LLM, generated before release and reviewed by hand** (recommended) | All bundled words and new word updates | Cheap, high quality, works offline, covers EN + UA. Store the results in `Words.db` and spot-check them. |
| **2. Apple Foundation Models framework** (iOS 26+, on-device) | Optional runtime extra, such as an "easier clue" button | Free and offline, but only on phones with Apple Intelligence (iPhone 15 Pro and newer, switched on). Ukrainian support is doubtful. Always fall back to the stored clue. |
| **3. Open dictionaries** (English WordNet; Wiktionary for UA) | Source material to feed into option 1 | WordNet has a permissive license. Wiktionary's CC BY-SA requires attribution and sharing under the same license. Rewrite the definitions into clues. |
| **4. Server-side LLM with caching** | Players' custom word lists (Premium feature) | Needs a small backend and costs a little per word |

**Sketch of the generation pipeline (option 1):**

```text
Prompt (per word, per language):
  Write a short clue (max 12 words) for the {language} word "{word}".
  Category: {category}. Difficulty: {Easy|Medium|Hard}.
  Rules: never use the word itself, its root, or a translation of it;
  no letter counts; plain language suitable for all ages.
  Return JSON: {"clue": "...", "easier_clue": "..."}
```

Run checks on each result before saving it:
- reject the clue if it contains the word or its root (lowercase both, then compare stems or the first N letters)
- reject clues over the length limit
- flag a random 5–10% of clues for manual review, plus every clue in the Ukrainian categories that have only 1–3 words

Store `easier_clue` in a new column. It becomes a cheap hint type ("Get an easier clue") for the hint economy in §5.

**On-device extra clue (option 2), sketch:**

```swift
import FoundationModels

func easierClue(for word: String, language: String) async -> String? {
    guard SystemLanguageModel.default.isAvailable else { return nil }   // fall back to stored clue
    let session = LanguageModelSession(instructions:
        "You write short, kid-friendly word-game clues. Never reveal the word or its root.")
    let response = try? await session.respond(to:
        "Give an easy one-sentence clue in \(language) for the word \"\(word)\".")
    guard let clue = response?.content,
          !clue.localizedCaseInsensitiveContains(word) else { return nil }
    return clue
}
```

### 6.7 How many words the app should have

**How fast players use up words** (estimate, not measured data; check it against analytics): a word takes about 15–25 s, so a game uses about 5–8 words (2 min), 12–20 (5 min) or 25–40 (10 min). A keen player who plays 2–3 games a day uses about **30–50 words a day**. At that pace the current 100 free words last 2–4 days, and all 683 words last about 2–3 weeks. After that words repeat, and for someone who paid once, that feels like the app is finished.

**Targets per language:**

| Pool | Words | Why |
|---|---|---|
| **Free** | about **200** (now 100) | About a week of play: long enough to get hooked, and the "free words running out" offer still comes at the right moment |
| **Premium at 2.0 launch** | about **2,500** | About 2–3 months of daily play before repeats |
| **Free updates for Premium** | **+150–300 words** every 1–2 months, up to about **5,000** | Keeps the "everything forever" promise and supports price increases (§5.2) |
| **Daily Challenge** | 5 a day, about **1,800 a year**, a separate pool | Everyone gets the same words, so they shouldn't be words the player has already seen |
| **Per category** | at least **50–80** | Picking a category needs enough depth. Most categories have about 20–25 now, and some Ukrainian ones have only 1–3. |
| **Difficulty mix** | about 30% Easy / 40% Medium / 30% Hard | Matches the current mix and makes a difficulty setting work |

For example, 30 categories × 80 words ≈ 2,400 words.

**Word length:** the 5×5 grid has only 25 cells. Long words (up to 15 letters in English and 18 in Ukrainian today) leave little room for decoy letters and make the puzzle easy. Keep words at **4–10 letters on 5×5**, and use longer words in the 6×6 mode.

**Quality beats quantity:** players know only a few thousand everyday nouns, so going past about 5,000 means obscure words that feel unfair. Make content last in other ways:
- **Let words come back after a while**, for example after 60 days, and bring back missed words sooner.
- **Write several clues per word** (§6.6), so a repeated word feels new.
- **Use other modes**: grid sizes, Survival and Blitz all get more play out of the same words.

---

## 7. Suggested roadmap

| Release | Contents | Target KPI |
|---|---|---|
| **2.0: Swift parity** | Native rewrite, StoreKit 2, bug fixes, data migration, **paywall with price**, analytics, about 2,500 words per language | Crash-free ≥ 99.5%, no Pro-entitlement regressions |
| **2.1: Conversion** | Paywall triggers at intent moments, tighter free hint limits, free-word progress bar, new-record celebration, 200 free words | Paywall-view → purchase ≥ 3–5% |
| **2.2: Retention** | Daily Challenge with share card, streaks, local notifications, Game Center | D1 ≥ 35%, D7 ≥ 15% |
| **2.3: Content** | Category and difficulty selection, 4×4/6×6 grids, new words (free for Premium), first price increase | Install → Premium ↑ |
| **2.4: Platform** | Remote content updates, iCloud sync, widgets, themes | D30 retention ↑ |
| **2.5+** | More languages, learning mode, custom lists, duels, optional rewarded ads | Install → Premium ↑, organic installs ↑ |

---

## 8. Summary

- **The migration is feasible and low-risk.** The codebase is small and cleanly layered (Model / ViewModel / View). The bundled SQLite DB and preference keys can be reused, and StoreKit 2 picks up existing purchases automatically. The main strategic question is Android.
- **The rewrite is a chance to fix** about 9 real bugs, including grid-generation randomness and the record detection that never fires.
- **For revenue, the order is:** first show the price and put the offer where intent is high, then make the free tier create real friction, then add retention loops (daily challenge, streaks), and keep adding words and features that Premium owners get for free, raising the price as the app grows. All of this works with the single one-time payment. The data model (categories, complexity, multi-language tables) already supports most of this.
