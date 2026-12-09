# Changelog

All notable changes to this project will be documented in this file.


## [Unreleased] - 2026-01-09

### Source (`src/`)

- **Boolean attributes now honor `="false"`.** Writing `show-discussions="false"`,
  `allow-retry="false"` or any other boolean attribute with the value `false` now
  turns the feature off. Previously Lit read attribute presence only, so `="false"`
  switched a feature **on**, and the six properties that default to on
  (`show-content-stats`, `show-assignments`, `show-discussions`, `compare-modules`,
  `allow-retry`, `show-feedback`) could not be turned off from course HTML at all.
  Shared converter in [src/lib/utils/boolean-attribute.ts](src/lib/utils/boolean-attribute.ts).
  - **Check existing course pages.** Any page that wrote an off-by-default attribute
    as `="false"` (for example `sync-from-course="false"` or `hover-shadow="false"`)
    was getting that feature *enabled*; after this change it is disabled, which is
    what the markup always said.
  - Internal lifecycle flags (`loaded` on seven components, `reviewExists` on
    `uga-rating`) moved from `@property` to `@state`. They were never meant to be set
    from markup and no demo or course page sets them.
- **`uga-course-analytics` marked work in progress.** `group-by` is declared but never
  read, so only module grouping happens whatever the attribute says. The per-module
  assignment and discussion figures come from round-robin distribution in
  `analytics-utils.ts` rather than real attribution, and discussion participation is
  estimated rather than counted. Documented in the source, on the demo page, and in the
  properties table; the component needs a thorough review before its module-level
  numbers are used for decisions about students.
- Added [src/README.md](src/README.md) and [src/archive/README.md](src/archive/README.md); moved unused modules to `src/archive/`.
- `uga-accordion` and `uga-slideshow` use `loadData()` instead of raw `axios.get`.
- `uga-accordion`: element ids are now unique per accordion (`uga-accordion-1-button-0`, etc.), so several accordions on one page no longer share ids. The "Open All" button is no longer hidden from screen readers (`aria-hidden` removed) and points `aria-controls` at its list; each item button now references its panel with `aria-controls`.
- `uga-footer`: `@customElement` registration; removed debug `console.log` calls.
- Updated [src/types/global.d.ts](src/types/global.d.ts) (bundled axios note; `window.D2L`).
- **Design System compliance pass.** Removed styling that wasn't sourced from the UGA
  Online Design System, across both `demo/` and the shipped components:
  - `demo/*.html` (25 files): removed the redundant Prism.js CDN includes (syntax
    highlighting already comes from the DS's own bundled Prism via `base.css`/
    `scripts.js` — verified `<uga-code>` still highlights correctly with zero Prism
    scripts loaded on the page); removed system-font overrides that fought the DS's
    Merriweather/Merriweather Sans/Oswald fonts (`course-analytics.html`, `quiz.html`,
    `quiz/quiz10.html`, `quiz/quiz20.html`); replaced the hand-rolled, hardcoded-hex
    boilerplate CSS (`.component-demo`, `.demo-description`, `.demo-example`,
    `.demo-props`, `.category-header`, `.intro`, `h1`, `.back-link`) with real DS
    `util-*` utility classes; converted the four duplicated yellow "Instructor Note"
    boxes and several ad hoc note/warning boxes to actual `<uga-callout>` usage.
  - `uga-callout`, `uga-course-calendar`, `uga-quiz`: annotated every hardcoded color
    that exactly matches a DS palette token, and left a comment explaining the ones
    that don't (DS has no alert component, no green, and no error-red distinct from
    brand red, so quiz correct/incorrect feedback and the calendar's status colors
    stay deliberately custom).
  - `uga-slideshow`: removed a dead, fully-duplicated `static styles` block — it had
    zero effect (this component overrides `createRenderRoot()` for light DOM, which
    bypasses Lit's `static styles` adoption entirely), so only the inline `<style>`
    in `render()` was ever actually applied.
  - `uga-assignment`, `uga-course-analytics`, `uga-duedate`, `uga-course-calendar`,
    `uga-elc-google-sync`, `uga-instructor-note`, `uga-footer`: replaced hand-rolled
    error/warning boxes with `<uga-callout>`. `uga-duedate` and `uga-assignment`'s
    fully hand-styled tables were simplified to bare `<table>` markup, which the DS
    auto-styles with no class needed.
  - `uga-image`'s shadow-utility fallback rules were verified against the live DS
    `base.css` (byte-for-byte match) and kept, with a clearer comment on why they
    exist (first-paint race before `base.css` finishes loading).

### Bug Fixes

- `uga-video`: **Multiple videos on one page could fail to load.** `playerid` feeds directly into the Kaltura embed container's DOM id and defaults to the same fixed value when omitted, so two `<uga-video>` elements that both omitted `playerid` (or that were given the same explicit `playerid`) rendered container divs with identical ids — Kaltura's `setup()` threw "target id provided is already in use" for the second one, which then displayed "This video failed to load." Each instance now mixes a unique per-instance id into its container id, so `playerid` can be omitted or reused freely across elements.
- Resolved `tsc --noEmit` errors across `uga-assignment`, `uga-course-calendar`, `uga-quiz`, `uga-toc`, `analytics-utils.ts`, and `d2l-client.ts` (type/null-safety fixes; no other behavior changes). Added the missing `kaltura-secrets.example.ts` template referenced by docs.
- `uga-quiz`: **True/false questions could never register as correct.** The rendered radio options compared against boolean literals (`correctAnswer === true`) and passed hardcoded `'true'`/`'false'` strings to the grader, but true/false questions store `correctAnswer` as an option index (0/1) exactly like multiple-choice, per [docs/QUIZ_JSON_FORMAT.md](docs/QUIZ_JSON_FORMAT.md) and the grading logic. Switched the true/false render path to the same index-based comparison already used for multiple-choice (merged into one `case` — the two branches were otherwise identical).
- `csv-parser.ts`: True/false questions imported from eLC CSV now emit `options: ["True", "False"]` and a numeric `correctAnswer` (0/1) instead of a boolean, matching the index-based contract above. Without this, CSV-imported true/false questions rendered with no selectable answers.
- `demo/quiz/quiz-demo.json`: updated its true/false sample question to the `options` + numeric `correctAnswer` format for the same reason.

### Scripts

- Added [scripts/README.md](scripts/README.md) and `npm run quiz:csv-to-json`; updated Kaltura/CSV script usage in docs.

### Dependencies and repo hygiene

- Removed orphan `server/video-analytics/` (leftover `node_modules` after feature removal).
- Added `tsx` devDependency; `server/**/node_modules/` in `.gitignore`.
- `.gitignore`: `.env`, `.env.local`, `.env.*.local`; `package.json` name aligned to `uga-lit-components`.
- `npm audit fix` (0 vulnerabilities after update); axios security patches via dependency bumps.
- Documented **bundled axios** in README, copilot-instructions, and Cursor rules (replaces outdated “global axios only” guidance).

### Documentation

- `demo/video.html`: added a **Kaltura analytics** section covering what a play records (eLC username and course), how to read Kaltura's metrics for click-to-play videos, where to find the dashboards, and when playback falls back to anonymous.
- Removed the unused `demo/quiz/` fixtures (`quiz10.html`, `quiz20.html`, their JSON, `quiz-demo.json`, `quiz-sync-note-basic.html`) and updated the docs that pointed at them. `quiz-sample.json`, `quiz-sample.csv` and `quiz-sync-note.html` remain as the quiz templates.
- Added root [`CLAUDE.md`](CLAUDE.md) and [`docs/CLAUDE_CODE_HANDOFF.md`](docs/CLAUDE_CODE_HANDOFF.md) for Claude Code onboarding; linked from `docs/README.md`, `docs/cursor/README.md`, and `WORKSPACE-HANDOFF.md`.
- Consolidated root planning markdown into [`docs/planning/`](docs/planning/) (`FEATURE_REQUESTS`, `ROADMAP`, `valence-backlog`, `performance`); archived January 2026 originals under [`docs/planning/archive/`](docs/planning/archive/); root files are redirect stubs.
- README, `WORKSPACE-HANDOFF`, and `src/README` aligned for agents: no root `index.html`, 21 components, bundled axios, links to planning index.
- Added [`docs/README.md`](docs/README.md) as the documentation index for agents and authors.
- Moved vendored D2L Developer Platform copies to [`docs/archive/d2l-platform-reference/`](docs/archive/d2l-platform-reference/) (prefer Valence online docs for Lit work).
- Renamed `docs/D2L_QUIZ_DROPBOX.md` → [`docs/QUIZ_DROPBOX_SETUP.md`](docs/QUIZ_DROPBOX_SETUP.md).
- Added [`docs/COURSE_CALENDAR_FORMAT.md`](docs/COURSE_CALENDAR_FORMAT.md) for `uga-course-calendar` JSON/CSV.
- Extended [`docs/cursor/api-references.md`](docs/cursor/api-references.md) with in-repo feature doc links; linked [`WORKSPACE-HANDOFF.md`](WORKSPACE-HANDOFF.md) from [`docs/cursor/README.md`](docs/cursor/README.md).

### Repository

- Removed **`elc-google-sync/`** (standalone React “Course Template Manager” duplicate of Drive sync). Canonical app: **`uga-drive-elc-sync`**. Widget spec: [docs/ELC_GOOGLE_SYNC_SPEC.md](docs/ELC_GOOGLE_SYNC_SPEC.md).
- **Demo pages:** 10 pages (`accordion`, `assignment`, `circles`, `code`, `duedate`, `instructor-note`, `quiz`, `rating`, `tabs`, `video`) had a static `/shared/ugaonline/js/uga-components.js` bundle script, so `npm run dev` couldn't load the component bundle locally (404). Switched them to the same localhost-vs-eLC swap already used by `uga-footer` and the other demo pages (e.g. `callout.html`).

### uga-video

- **Removed `includerating` and `topic-id`.** `uga-video` no longer renders a `<uga-rating>` or marks the eLC content topic complete; both attributes are ignored. To collect ratings, place a `<uga-rating>` after the video (see `demo/rating.html`). Docs and demos updated to drop both attributes.
- Removed **Kaltura Djinn** integration (`enable-djinn`, `djinn-api-base`, `djinn-api-key`, Q&A panel, and `docs/KALTURA_DJINN_D2L.md`). Caption Q&A belongs in the Brightspace agent framework, not this component.
- **Kaltura embed:** every video now renders via Kaltura's Dynamic Embed method (`KalturaPlayer.setup()` mounted into a generated `<div>`), matching what Kaltura's own Share & Embed dialog produces — the old plain-`<iframe>` fallback (used when `topic-id` was omitted) has been removed.
- **`playerid` selects the Kaltura player again** — it is the **uiConf ID**, the number after `uiconf_id/` in the Kaltura embed code, and it is what carries program/college branding and automatic end cards. Default **`57494843`** ("UGA Online Lit Component Player") when the attribute is omitted. This reverses the previous entry below, which made `playerid` the container `<div>` id: that number is an arbitrary timestamp in Kaltura's embed snippet, not a player, so every video rendered in one hard-coded player and branded players were unreachable.
  - Course HTML carrying the retired default `playerid="660400380"` keeps working: it is not a valid uiConf ID (Kaltura returns 404), so it falls back to the default player with a console warning. Update those pages to a real uiConf ID, or drop the attribute.
  - Different players on one page each load their own player bundle (roughly 4-5 MB apiece), so prefer a single player per page unless the branding genuinely differs.
- **Removed the username/classlist video format.** A data file whose `data` was an object keyed by instructor username is no longer supported; only the flat array (`{"data": ["1_abc", "1_def"]}`) is. That path fetched the whole course roster to resolve a filename, and matched `RoleId === 195`, which is the *student* role elsewhere in this repo, so it was selecting the wrong users.
- **`ou` is honored.** An author-supplied `ou` attribute is no longer overwritten by the course ID parsed from the URL, so a nested `<uga-rating>` posts into the intended course.
- `videodata`, `loaded`, `videos` and `versions` are internal state and are no longer settable as attributes or properties.
- Fixed: moving an `<uga-video>` in the DOM (D2L content panes, tabs, slideshows) duplicated its video list and left an empty black player behind. Fixed: a page with several videos could fire a burst of identical `whoami` requests during playback, and could send duplicate topic-completion calls.
- **Previous behavior, now reversed:** `playerid` was the embed's player ID (the `kaltura_player_<N>` number), used as the container/`targetId`, with `partnerId` (1727411) and `uiConfId` (52620262) as fixed constants and a default player ID of `660400380`.
- Removed `entryTitle` from `KalturaPlayer.setup()`. Playkit 7.276 does not read it (the string appears nowhere in the player bundle), and populating it required two cross-origin Kaltura calls from the render path. The Kaltura-reported name is no longer fetched at all (its only consumer was the `includerating` integration, since removed).
- Fixed: `videoid` and `playerid` changing on an already-connected `<uga-video>` (not just on initial page load) now correctly updates the rendered video/player.
- Removed custom **video analytics** (`sendVideoEvent`, `window.UGA_VIDEO_ANALYTICS_*`, Vite `/api/video-analytics` proxy, and `server/video-analytics/`). D2L topic completion via `topic-id` was later removed as well (see above).
- A video that fails to load now shows a visible "This video failed to load" message instead of a silent blank player, and logs the player/entry IDs to the console for troubleshooting.

### uga-quiz

- Fixed: **Start** and **Retake** could get trapped on the completed screen instead of returning to the quiz. A new internal `isRetaking` state tracks the transition so the completed-screen check no longer re-triggers after a retake begins.

### uga-image

- Added opt-in **`shadow`** attribute for static Design System elevation: `base`, `deep`, `tinted` (deep red), or explicit `base--red` / `deep--red` / `base--blue` / `deep--blue`. Includes CSS fallbacks when the host page lacks the Design System's shadow utility classes. Ignored when `hover-shadow` is set.
- Added opt-in **`hover-shadow`** attribute so the image lifts (base → deep elevation) on hover as a click affordance; off by default so existing courses are unchanged.

### uga-footer

- **Accounting (`acct`):** logo corrected to the Terry College of Business Master of Professional Accountancy lockup at `/shared/ugaonline/templates/acct/img/MPA_logo_Horizontal_CW.png`; alt text now reads "Terry College of Business, Master of Professional Accountancy". Default logo link now goes to the program page at `online.uga.edu/degrees-certificates/master-of-professional-accountancy/`. Upload the new file to Manage Files before deploying the bundle.
- **Terry College of Business:** template code `terry` with logo `/shared/ugaonline/templates/terry/img/TERRY_logo_Banner_CW.png`
- **Academic Integrity:** template code `academicintegrity` with logo `/shared/ugaonline/templates/academicintegrity/img/AcademicIntegrity_logo_Formal_CW.svg` and default link `integrity.uga.edu`.
- **Franklin College of Arts and Sciences:** template code `franklin` with logo `/shared/ugaonline/templates/franklin/img/FRANKLIN_logo_ExtremeHorizontal_CW.svg` and default link `franklin.uga.edu`.
- **School of Law:** template code `law` with logo `/shared/ugaonline/templates/law/img/LAW_logo_Formal_CW.svg` and default link `law.uga.edu`.
- **Mary Frances Early College of Education:** template code `education` with logo `/shared/ugaonline/templates/education/img/COE_logo_Banner_CW.png` and default link `coe.uga.edu`. Upload the logo to Manage Files before deploying the bundle.
- Optional **`name`** attribute as alias for **`program`** (e.g. `name="terry"`); if both are set, `program` wins. Demos and setup text updated.
- Fixed: legacy flat-JSON footer data (logo fields at the payload root instead of nested under `logo`) failed to parse under the stricter `FooterData` type. Added a `FlatLogoFooterFields`/`FooterRawPayload` type so both the nested and legacy flat shapes are accepted.

### uga-toc

- Optional **`headings`** attribute to choose which heading tags are included (comma-separated, e.g. `h2,h3,h4` or `2,3`). Default remains **`h2,h3`**.
- Demos and docs updated in `demo/toc.html`, `demo/index-all-in-one.html`, and `demo/QUICK_START.md`.

### uga-callout

- Added new `uga-callout` component for semantic callout blocks rendered as `<aside>` with slot content
- Supports five fixed callout types with consistent brand-color mapping: `note`, `important`, `tip`, `example`, `warning`
- Added optional `label` property rendered as a bold `<p>` pseudo-heading (not an h2/h3, so TOC heading scans are unaffected)
- Added demos in `demo/callout.html` and `demo/index-all-in-one.html`, plus setup/reference docs in `demo/setup.html`, `demo/QUICK_START.md`, and `README.md`

### uga-course-calendar

- Added new `uga-course-calendar` component for rendering full week-by-week course calendars from JSON (static or program data source)
- Supports row types (`open`, `due`, `holiday`, `deadline`, `exam`, `final`, `lastday`, `admin`), legend metadata, due tags, and optional embedded `uga-duedate`
- Added optional `sync-due-status` mode to reconcile calendar date cells with live eLC assignment due dates by matching `dueTags[].folderId`
- Added demo assets: `demo/course-calendar.html` and `demo/course-calendar-demo.json`
- Updated docs in `demo/index-all-in-one.html`, `demo/setup.html`, and `README.md`
- Added CSV input support with `type="csv"` using flat rows grouped by `weekLabel`
- Added instructor CSV starter template `demo/course-calendar-template.csv` and sample `demo/course-calendar-demo.csv`

### uga-elc-google-sync (eLC ⇄ Google Drive sync widget — MVP)

- New **admin-only** component `uga-elc-google-sync` (formerly `uga-template-manager`): read-only **content preview** (TOC module counts for live + template OU), stub mode for local demos, gated by `admin-role-names` / `admin-role-ids`
- Docs: [docs/ELC_GOOGLE_SYNC_WIDGET.md](docs/ELC_GOOGLE_SYNC_WIDGET.md), [docs/COURSE_TEMPLATE_API_SPIKE.md](docs/COURSE_TEMPLATE_API_SPIKE.md); minimal Drive upload service under [server/drive-upload/](server/drive-upload/)
- Demo: [demo/elc-google-sync.html](demo/elc-google-sync.html); listed in README and setup.html. Export / Clear / Back-copy actions are placeholders until Valence spike completes
- Companion folder `elc-google-sync/` (formerly `template-manager/`) previously held the standalone React app + Node API and SPEC.md—**removed**; see **Repository** under [Unreleased] for replacements

### Demo pages (instructional designers)

- Reviewed demo HTML for eLC terminology, consistent production script path (<code>/shared/ugaonline/js/uga-components.js</code>), and clearer quiz/course file path guidance (prefer same-folder filenames or full paths from Manage Files)
- Removed <code>demo/demo-inline-code.css</code> (demo-only; not part of eLC bundle)
- Added “For instructional designers” setup blurb + link to `demo/setup.html` on standalone demos; expanded hub intro on `demo/index-all-in-one.html`
- <code>course-analytics.html</code>: back navigation, localhost vs production script note, whitespace fix
- <code>setup.html</code>: quiz data format clarified (JSON default; CSV optional)

### uga-footer — Abbreviated program codes

- **Program attribute now uses abbreviated codes** (e.g. `msw`, `acct`, `envgeology`, `general`, `ool`) instead of full names
- Template data path: `/shared/ugaonline/templates/{program}/data/footer.json`; logo paths configured per program in component
- Programs with logo: **acct**, **envgeology**, **general**, **msw**, **ool**. Programs without footer logo: cvle, datascience, highered, publichealth
- Added `PROGRAM_DISPLAY_NAMES` for accessible logo alt text. Docs updated in `footer.html`, `setup.html`, `index-all-in-one.html`

### ✅ Quiz & Grade Sync (Quiz Demo 2)

- **Quiz submission and grade sync confirmed working** with eLC assignment "Quiz Demo 2" and linked grade item
- **uga-quiz-grade-sync** supports **dropbox-assignment-name** (e.g. "Quiz Demo 2") as well as **dropbox-folder-id** for resolving the assignment
- Grade export now scales quiz points to the grade item's **MaxPoints** and sends the correct D2L **IncomingGradeValue** payload (Numeric type), resolving 400 errors when updating grades
- **Documentation and demos updated**: README components table, `docs/D2L_QUIZ_DROPBOX.md`, `demo/setup.html`, `demo/QUICK_START.md`; instructions aligned on making the assignment visible, Text or File submissions, and using dropbox-assignment-name or dropbox-folder-id

### 🎨 Branding Updates

- **Rebranded all D2L/Brightspace references to eLC** across components, demos, and documentation
- Removed "Note: Requires D2L API access" callouts from demo pages and component error displays
- Updated comments, error messages, and user-facing text to use eLC terminology

### 📚 Documentation Enhancements

- **Added Google Drive links for example JSON files** in demo documentation
- Components with example files: accordion, tabs, slideshow, circles, footer, instructor-note, videos
- Standardized link format: "Download [filename] to modify and upload it to your course files"
- Updated both `index-all-in-one.html` and individual component demo pages
- **Updated `index-all-in-one.html` to match individual demo files**:
  - Split video section into "Single Video" and "Multiple Videos from JSON File" sections
  - Updated assignment and due date code examples with comprehensive filtering examples
  - Added Google Drive links to all JSON file examples in setup section (videos-demo.json)
  - Updated setup section structure to match `setup.html`
  - Added Component-Specific Setup section with eLC API components information
  - Changed setup instructions to match `setup.html` format (removed "Upload the Bundle" step, added full HTML template)

### 🐛 Bug Fixes

#### uga-toc

- **Fixed missing `rootLevel` variable** declaration causing runtime errors
- **Implemented auto-ID generation** for headings without IDs
- Added slug generation algorithm with collision detection
- Ensures all TOC links navigate correctly even when headings lack manual IDs
- Type-safe null checking for tocList and heading elements

#### uga-video

- **Fixed multiple video player initialization issue** by adding unique component IDs to container elements
- Prevents "target id already in use" errors when the same video ID appears in multiple components on the same page
- Uses Lit's `updated` lifecycle method for more reliable player initialization timing

### 🔧 Component Improvements

#### uga-duedate

- **Assignment names are now hyperlinked** (matching Assignment component behavior)
- Users can click directly to assignments or discussions from the due date table
- Added enrollment checking to generate appropriate student/instructor links
- Implemented `getAssignmentLink()` method for consistent link generation

## [Unreleased] - 2025-11-18

### 🎉 Major Updates

#### Demo System Restructure

- **Separated component demos into individual HTML files** for easier testing and reference
- Created 15 dedicated demo pages (one per component + setup guide)
- Maintained comprehensive `index.html` as component gallery with navigation cards
- Preserved original unified demo as `index-all-in-one.html` for reference

#### New Demo Pages

- `accordion.html` - Accordion component demo
- `assignment.html` - Assignment component demo
- `circles.html` - Circles component demo
- `code.html` - Code block component demo
- `duedate.html` - Due date component demo
- `footer.html` - Footer component demo
- `instructor-note.html` - Instructor note component demo

- `rating.html` - Rating component demo
- `return-to-top.html` - Return to top component demo
- `slideshow.html` - Slideshow component demo
- `tabs.html` - Tabs component demo
- `toc.html` - Table of contents component demo
- `video.html` - Video component demo
- `setup.html` - **NEW** Comprehensive setup and usage guide

### 🔧 Component Improvements

#### uga-accordion

- **Refactored to match original JavaScript pattern** from data-loader abstraction
- Changed to direct `axios.get()` calls for better transparency
- Added lazy loading: `init()` only called when component renders
- Fixed TypeScript compilation issues with array indexing using `findIndex()`
- **Added `<span class="icon"></span>` inside button elements** for +/- icon support
- Improved error handling and data structure validation

#### uga-video

- **Enhanced Kaltura player integration** with script injection pattern
- Added logo/watermark hiding capability: `logo: { disabled: true }` in UI config
- Eliminated scrollbar issues by using direct DOM container instead of iframe
- Implemented player instance caching to prevent multiple script loads
- Added proper cleanup and player lifecycle management
- Improved aspect ratio handling with `aspect-ratio: 16 / 9`

#### uga-assignment

- **Added axios detection and graceful degradation**
- Display friendly error message when D2L APIs unavailable (demo mode)
- Better error handling for missing assignment data

#### uga-footer

- **Complete rewrite with full UGA footer structure**
- Fixed logo image paths from `/img/` to `/images/` on design.online.uga.edu
- Self-contained implementation with embedded HTML structure

#### uga-toc

- **Modified heading scanning to h2 and h3 only** (previously h1-h4)
- Reduces clutter by excluding h4 "Properties" headings from table of contents
- Better navigation focus on major sections and subsections

### 📝 Documentation Updates

#### README.md

- Updated to reflect demo system restructure
- Added Kaltura video integration details
- Clarified component architecture patterns
- Enhanced troubleshooting section

#### QUICK_START.md

- Updated file structure to include all new demo pages
- Added instructions for individual component demos
- Clarified local development vs. D2L deployment workflow

#### New: CHANGELOG.md

- This file! Comprehensive record of all changes

#### Demo Documentation

- All demo pages include "Back to All Components" navigation link
- Updated index.html with links to individual component demos
- Added comprehensive setup.html with troubleshooting and best practices
- Updated TOC documentation to reflect h2/h3 scanning behavior

### 🐛 Bug Fixes

#### Critical Fixes

- **Fixed accordion icon display issue**: Added `class="js"` requirement to `<html>` tag in demo pages
  - Required for UGA CSS `.js .cmp-accordion__button::after` pseudo-element styles
  - Applied to accordion.html and index.html
- **Fixed footer logo path**: Changed from `/img/` to `/images/` on design.online.uga.edu domain
- **Fixed assignment component axios errors**: Added detection and graceful fallback for demo mode
- **Fixed TOC clutter**: Reduced heading scan to h2/h3 to exclude repetitive h4 "Properties" entries

#### TypeScript Fixes

- Fixed accordion array indexing with proper `findIndex()` usage instead of string index
- Improved type safety throughout refactored components

### 🎨 Styling & UX

- Maintained consistent styling across all demo pages
- Added category-based navigation cards to index.html
- Improved code block syntax highlighting with Prism.js
- Enhanced property documentation tables with better formatting
- Added visual hierarchy with category headers (Content, Media, Interactive, Navigation, Instructor Tools)

### 🏗️ Architecture

#### Build System

- No changes to Vite configuration (single bundle output maintained)
- All components still register via `src/all.ts` entry point
- Build output: `dist/js/uga-components.js` (unchanged)

#### Component Patterns

- **Light DOM rendering maintained** across all components: `createRenderRoot() { return this; }`
- **Direct axios pattern** now preferred over data-loader abstraction (see accordion refactor)
- **Lazy loading pattern** implemented in accordion for better performance
- **Script injection pattern** for Kaltura player provides full configuration control

### 📁 File Structure Changes

```
demo/
├── index.html                    # Main navigation gallery (updated)
├── index-all-in-one.html        # Original comprehensive demo (preserved)
├── setup.html                    # NEW: Setup and usage guide
├── accordion.html                # NEW: Individual demo pages
├── assignment.html               # NEW
├── circles.html                  # NEW
├── code.html                     # NEW
├── duedate.html                  # NEW
├── footer.html                   # NEW
├── instructor-note.html          # NEW
├── module-feedback.html          # NEW
├── rating.html                   # NEW
├── return-to-top.html            # NEW
├── slideshow.html                # NEW
├── tabs.html                     # NEW
├── toc.html                      # NEW
├── video.html                    # NEW
├── QUICK_START.md                # Updated
├── README.md                     # Updated
└── *.json                        # Demo data files (unchanged)
```

### 🔄 Migration Notes

#### For Existing Users

1. **No breaking changes to component APIs** - all existing usage continues to work
2. **Demo restructure is additive** - original demo preserved as `index-all-in-one.html`
3. **Accordion refactor is internal** - same external API, improved implementation
4. **Video component enhancements** are backwards compatible

#### CSS Requirement for Accordions

- **Action Required**: Add `class="js"` to `<html>` tag in pages using uga-accordion
- Example: `<html lang="en" class="js">`
- This enables UGA CSS icon styles for expand/collapse indicators

#### TOC Behavior Change

- **Table of Contents now scans h2 and h3 only** (previously h1-h4)
- Review TOC output if you rely on h4 headings appearing in navigation
- This change improves navigation clarity by focusing on major sections

### 🚀 What's Next

#### Recommended Actions

1. Review individual component demo pages for updated usage patterns
2. Read `setup.html` for comprehensive deployment guide
3. Test accordion components with `class="js"` on HTML element
4. Prefer `loadData()` for JSON-driven components (accordion, slideshow, footer) — see `src/lib/data/data-loader.ts`
5. Check TOC components to ensure h2/h3 filtering meets your needs

#### Known Limitations

- Valence-backed components (assignment, duedate, rating, instructor-note, quiz, etc.) require a real **eLC session** (`window.D2L`, course OU, XSRF) — local `npm run dev` is often UI-only unless mocked
- Kaltura video component requires valid video IDs and player configuration
- **axios is bundled** in `uga-components.js`; outside eLC, mock `window.D2L` and course context as needed for API components

---

## Version History

**Current:** [Unreleased] — accumulated changes on `develop` (see sections above)  
**Previous:** 1.0 baseline
