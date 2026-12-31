# Teacher Book

Mr. Lewis's high school art curriculum book: Drawing & Painting, two levels.
**Top priority in the library** (order: Teacher → Coaching → Ramination and Codex, tied).
Public repo, and the site is served at https://zjaylewis94.github.io/teacher_book/ once `index.html` exists.

## Privacy rule
This repo is public. **Never add student names, grades, rosters or photos of student work** that
identify a student. Curriculum, lessons, worksheets and teacher-made examples are fine.

## Curriculum structure
From Zach's plan snapshot (Drive screenshot dated Aug 26, 2026). Semester 2 is still being written.

Every unit has three tiers, **T1 / T2 / T3**, plus a **Wild Card project**. T1 opens with an intro worksheet;
in the advanced course it's "Intro Worksheet+".

| | DP 1-2 (intro) | DP 3-4 (advanced) |
|---|---|---|
| **Semester 1** | 1 Pencil · 2 Pen & Ink · 3 Tempera · 4 Water Color | 11 Adv Pencil · 12 Adv Pen & Ink · 13 Acrylic · 14 Adv Water Color |
| **Semester 2** | 5 Colored Pencil · 6 Charcoal · 7 Pastel · 8 Scratchboard · 9 Animation · 10 Masterpiece | 15 Adv Colored Pencil · 16 Adv Charcoal · 17 Adv Pastel · 18 Lino Prints · 19 Adv Animation · 20 Masterpiece |

Examples of what's filled in so far (the text came from reading the screenshot, so some wording may be off):
Unit 1: Pencil Intro Worksheet, Value Practice, Shading with Forms, 1 Point Perspective Room.
Unit 11: Advanced Gradients, Constructing + Editing Form, Cast Shadow Studies, Surrealist Forms Landscape.
Wild cards include Tunnel Book, Food Truck, Inktober Sketchbook, Halloween Masks, Disco Ball Painting, Holiday Project (TBD).
Most Semester 2 units list only a T1 intro worksheet so far.

## The app
- `index.html` is the book (uploaded as `teacher_book.html` on Sep 27, 2026). Saved data: localStorage `teacher_book_v2`
  (v1 until Sep 28; on first load a v1 book is copied forward once and v1 is left in place as a fallback).
- **A saved book keeps its own copy of the curriculum**, so editing `SEED`/`CURRICULUM` alone never reaches Zach's
  devices. To ship new seeded content: raise `SEED.contentVersion` (now 4) and add a `migrateToVn()` step that
  `migrateContent()` calls; it runs first in `hydrateState()`. Zach asked (Sep 28) for old drafts and last year's
  courses to be deleted rather than archived; git history keeps them (e.g. `git show a44fbfd:index.html`).
- Loading (`initState`): a fresh device starts from `SEED` with `_ts: 0` and stores nothing until the first edit. An upgraded
  book is stored **without** bumping `_ts`. Both keep a newer copy on GitHub winning when Sync compares timestamps.
- The file was forked from a life-planner app. On Sep 28, 2026 the unreachable leftovers were removed: the home tab,
  calendar, brain dump and auto-sort, fitness, cookbook, lists, tasks and projects, the retired right sidebar, and a
  second structured unit viewer. The Teacher Book has one box (`teaching`). Don't bring those back by copying code
  from the other books.
- Navigation: `openChapter()`, `openUnit(courseId, unitId, projId)`, `openSection('notes')` and `findChapter()`.
  Sidebar groups live in `CHAPTER_GROUPS`. **Art Curriculum** holds Ramhaus (first), Intro, then the Draw + Paint
  courses from `S.curriculum`. Every unit is its own row, shown by default (tap a course header to fold it;
  `+ Add unit` shows in Edit mode). There's no Curriculum tab.
  On phones a project opens as a full-screen sheet with a Back button.
- **Ramhaus** maps 11 medium segments and the Free Expression studio (Masterpiece units 10 and 20) to the 20 unit IDs in `RAMHAUS_MEDIA`.
  The outer ring introduces foundations and the inner ring develops advanced concepts. `RAMHAUS_STUDIES` holds topic
  introductions. `RAMHAUS_LIBRARY` holds reusable mini lessons, artwork links and resources independently of the yearly plan.
  Each resource can have several topics. Combining topics narrows results to items matching all selected topics.
  `RAMHAUS_PROJECT_TOPICS` supplements keyword matches by stable project ID. A match does not establish teaching history.
  `RAMHAUS_ARCHIVE` lists reusable summaries by original course and inclusive PDF pages. These are historical
  activities, independent of this year's units. Use the same topic keys as the wheel. Keep scanned volumes
  in OneDrive. Only the local PDF picker or the dedicated shared library folder should supply the scans.
  Verify the indexed edition before enabling page links. A revised edition needs a new page map and digest.
  Keep each original `label` as the saved notes key when changing `display`. The wheel and index read projects
  from active courses. Fall versions and checklist extras have separate links outside the project totals.
  `RAMHAUS_KEYWORDS` matches skills to project names and descriptions. The Markers tool also checks materials.
  Page tools (rename, move, delete) are the ⋮ after the page tabs; chapter tools are the ⋮ on each sidebar row.
- GitHub Sync saves `teacher_book_data.json` to the **private `subroutine-data` repo**, which is the default. Any device still set to the
  public `SUBROUTINE` repo gets switched automatically. Its settings slot is `teacher_book_gh_cfg`.
  Since Oct 30, 2026 it merges piece by piece instead of overwriting the whole book. The book is flattened into pieces keyed by JSON path
  (id arrays walked by id, with `#order` and `#alive` entries), and each piece has a last-changed time. The file is
  `{format:'teacher_book_sync_1', items:{key:{v,t}}}` and the newest piece wins. Removed pieces stay as `null` tombstones.
  - Local bookkeeping is `teacher_book_sync` (hashes and times only, about 400 KB) plus `teacher_book_sync_at`.
  - `S.ui`, `S._ts` and `S.currEditMode` are per-device and never synced.
  - On its first sync, a device never edited (no `teacher_book_v2`) takes GitHub's copy whole. An edited one merges, and on ties GitHub wins.
  - The Sync dialog offers a token that Subroutine or Head Coach HQ already saved on that device.
- Every book shares one address (zjaylewis94.github.io), so they share one browser storage space of about 5 MB.
  Keys must be unique per book, and big attachments in one book eat into the others' room.

## Worksheets
`worksheets/` holds printable handouts. They're separate from the app, and each is a letter-size HTML page on the shared
theme `worksheets/worksheet.css`. The look is set by `worksheets/DESIGN_MANUAL.md` (see the design manual section below).
Each sheet has a black-and-white print version and, where useful, a `?color` copy for Classroom.
`node worksheets/export.js <page>.html [--front img/x.webp] --out pdf/<name>` builds the PDF and fails on overflow.
Read `worksheets/README.md` before making a new one, and extend the theme rather than starting a new look.
First sheet (Sep 30, 2026): Tunnel Book. The front is Zach's hand-drawn how-to, the back is "Building your scene"
(FG/MG/BG, depth tricks, scene ideas, planning boxes).

## Reference material (Google Drive)
`The Library/Educator/teacher_book/` (reorganized Sep 28, 2026; each file lives in one place, so don't copy
files between folders). Look up IDs with Drive search by title, because folder names are stable.
- `01 BOOKS/`: book-length references: the 7 21-Draw ebooks, Bargue drawing course, Loomis *Fun With a Pencil*,
  *The TextBook*, `VISCOM 1.pdf`. Read these for technique and project ideas.
- `02 CLASS DOCS/`: syllabi (D&P, AVID 2) and sub notes. Zach adds new syllabi and sub notes here.
- `03 IMAGE REFERENCES/`: artist references, pose and figure refs, lighting chart, creative-process
  diagrams, and `ART WORKFLOW.png` (Zach's own studio workflow).
- `04 HTML/`: standalone HTML exports (`teacher_book.html` is the Sep 27 upload of this repo's `index.html`).
- `05 FONTS & BRANDING/`: `MrLewis-Regular.ttf` / `.otf` and `Mr_Lewis_Font.png`, Zach's handwriting font.
  It's the candidate for the shared library theme and cover pages.
- **`ramhaus/` is this school year's curriculum: everything Zach uses as an art teacher.** It holds the
  UNIT GUIDES doc, `UNIT SNAPSHOT` (the Aug 26 plan screenshot), `RAMHAUS WHEEL.png`,
  `BAUHAUS CURRICULUM (Ramhaus inspiration).png`, and one folder per unit: `UNIT 01 PENCIL` … `UNIT 20 MASTERPIECE`
  (zero-padded, names match the curriculum). Units 01 and 11 hold worksheets, how-to images and source PSDs;
  the other 18 were created empty for Zach to fill. Use a unit folder's files when writing that unit's projects.
- `ramination/`: separate project; leave it alone unless asked.
- Head-coach files live in `The Library/Educator/coaching_book/head_coach/`, not here.

PSDs and full-resolution PNGs stay in Drive. GitHub rejects files over 100 MB, so only web-size exports
the book actually displays go in this repo.

## Worksheets: who makes what (Zach's call, Nov 16, 2026)
**Zach builds his worksheets by hand in Photoshop. Claude builds the scaffolding and the content.**
He found the code-built sheets "mechanical and too structured": typed text on a grid with hard outlines.
The boxes, borders and numbered headers are useful for *placing* things, so they now live in a guide layer
that he turns off before printing.
- **Layout guides:** `worksheets/templates/*.png`, ten transparent 2550 × 3300 px overlays (Letter at 300 dpi), built by
  `worksheets/templates/build.js`. Blue boxes mark zones; a dashed magenta line marks the 0.25 in print-safe edge.
  He loads one as the top layer, draws underneath, and hides it. Add or change a template there when he asks.
- **The 0.25 in border was only ever a print-bounds marker for him.** It doesn't need to be drawn on the finished page.
- **Claude's part:** the lesson content and wording, the guide templates, cut-outs and other plain materials
  (e.g. `u03_chameleon.html`; the game is spelled Meccha Chameleon), research on how other teachers lay out worksheets, and print files. Don't deliver a
  fully styled, code-drawn worksheet as the finished look unless he asks for one.
- He still wants to study other teachers' and designers' worksheets. When he shares references, pull out the layout
  patterns and turn the useful ones into new guide templates.
- The design manual below still holds for type, color, content preservation and print checks. Its border, boxed
  section and numbered-header rules now describe the **guide layer**, not the finished page.

## Worksheet design manual (Zach's spec, Nov 10, 2026)
**Every worksheet, practice sheet, project handout and classroom resource follows `worksheets/DESIGN_MANUAL.md`.**
Read it before building or restyling a sheet, and run its final checklist before delivering. It replaces the Oct 14
style guide. The short version:

- **Identity:** looks like a skilled art teacher designed and drew it by hand. Organized, functional, slightly imperfect.
  Never a glossy, generic AI infographic. Influences: Jay Conley, Proko, JeyRam, The Etherington Brothers, Jadokar, Skilltopus.
- **Page:** US Letter portrait, 0.25 in margin, a bold rounded border (about 10 pt) when it suits. Numbered sections.
  Unit, Tier and Points only when Zach supplies them. Body paragraphs are **not** boxed. Design around the information.
- **Type:** KC PaintedHand (titles), Papernotes (headings and body, about 12 pt), KC Beebosloth (thin accents only).
  No handwriting font: Zach dropped MrLewis on Nov 10. Line weights about 10 / 8 / 5 pt.
- **Fonts are licensed:** the files live in `worksheets/fonts/licensed/` (git-ignored). Never commit, distribute or embed
  them. PDFs are rebuilt from page images, and `pdffonts` must list none.
- **Color:** black and white first. Crayola-inspired color only where it teaches. Must still read in grayscale.
- **Illustration:** accurate, confident, hand-drawn. No clip art, gradients, speed lines, starbursts or expression marks.
  Real photos must be real, with usage rights.
- **No Rammy on worksheets.** He's for posters, animated shorts and special character content.
- **Content is preserved.** A style revision never changes instructions, numbering, points or terminology. Propose
  content changes separately.
- **Benchmark:** the Sumi-e sheets (`u12_sumi_e.html`, `u12_sumi_e_prelim.html`). Zach approved them.
- **Known limit:** code-drawn art is clean line art, not real pen draftsmanship. Zach found the Urban Sketching
  handout's drawing not good enough (Nov 10). For illustration-heavy sheets, ask for his drawing or supplied art
  and lay it out, rather than drawing it in code.

**Sheets that predate the manual** and still break it: the Unit 2 sheets, Tunnel Book and Life & Death use the
MrLewis handwriting font; the Sumi-e instruction page has a starburst; the Urban Sketching handout has a pigeon,
ribbon and scroll. Fix those when Zach asks for a restyle, not before.

**Next pages** (from his Oct 14 list): Contour Hand Illusion, Contour Objects Illusion, Zen Doodle plus a patterns
page, Ink Wash Blockout / Pen Texture.

## How we work
- The whole book is `index.html`: a single self-contained HTML file, vanilla JS, no build step.
- Work on a branch and open a PR. Zach merges from his phone. Don't push to `main`.
- Before opening a PR, check the page in headless Chromium (Playwright is installed) at 390px and 1280px
  wide, with no page errors.
- If a change alters the shape of the book's saved data, bump its localStorage key version.
- **Synced with the UNIT GUIDES doc on Sep 28, 2026** (content version 2):
  - Art Curriculum in the sidebar (`CURRICULUM` data) holds Draw + Paint 1–4, Units 1–20. Each project has its name, description,
    points and `suggested:true` where the doc says "(suggested)". Tier 2 is 4 pts, there's one Tier 3, and wild cards show as `WILD CARD`.
  - Carried-over write-ups: U1 Value Practice, Shading with Forms and 1 Point Perspective Room (from the old Ramhaus Unit 1),
    and U5 Koons Dog (from last year). Every other project says "Not written yet".
  - Syllabus → Project Overview and Year at a Glance were rewritten from the doc. The Sub Guide and Official Syllabus now say Tier 2 = 4 pts.
  - The old medium-by-medium unit chapters, old syllabus pages, old Ramhaus Unit 1 and last year's courses were deleted
    on Sep 28 at Zach's request (content version 4).
  - **Open question for Zach:** the syllabus letter grades (A = 15–20) assume a 20-point unit. Doc units now total
    20–28 points (e.g. Unit 3 is 2×2 + 4×4 + 8 = 28). Don't change the scale without him.
  - When the doc changes, re-read it and regenerate `CURRICULUM` from it rather than hand-editing (the Sep 28 build
    parsed the doc tabs and wrote the block programmatically), then bump the content version.

## Google Classroom posts (added Sep 30, 2026)
Every unit view has two tabs: **Projects** (the tier cards) and **Google Classroom** (copy-ready posts in Zach's saved
Classroom draft format: `[TIER n] Name` title, then **Description:**, two blank lines, **INSTRUCTIONS:** with typed
`1.` steps, a `    - Focus on…` line, two blank lines, `This project is worth up to **[X points]**`). Each post has
Copy title / Copy description buttons that copy rich HTML so the bold survives pasting into Classroom.
- Source of truth: Google Doc **CLASSROOM POSTS** (Drive `ramhaus/`, id `1r_d4TpPSjpRgAIOJb6Z50NwND8gT_z2rbrFaTWqO_tY`),
  one tab per unit (`UNIT 1: PENCIL`, `UNIT 2: PEN + INK`, …). It's separate from UNIT GUIDES on purpose: the guides
  are student-facing, the posts carry teacher-only "Attach:" notes.
- In the app the posts live in the `CLASSROOM_POSTS` constant, keyed by unit id. It's code, not saved state, so
  adding a unit needs no content-version bump or migration. **Zach's standing ask: when a unit's posts are finished
  in the doc, add them to `CLASSROOM_POSTS` in the same session** and open a PR.
- Done: **all 20 units** (144 posts, Sep 30, 2026). Every project in the UNIT GUIDES doc has a post except the two TBD wild
  cards (Digital Painting, Holiday Project), which are skipped until Zach defines them. Posts for projects the doc labels
  "(suggested)" carry `sug:true`: the app shows a *suggested* badge and the doc's Attach line starts "Suggested project ·".
  Wild cards Zach offers in more than one unit repeat in each unit's list (Unit 12 reuses Unit 2's five; Unit 11 has its own
  harder Tunnel Book and two-point Food Truck, per the guide). Every wild card title reads `[WILD CARD] Project Name`
  (Zach's call, Sep 30). Wild card points (4, or 8 for Festival of Arts) are Claude's guess except Inktober (1 point per 2 drawings).
- Known drift: Zach moved the Unit 1/11 wild cards (Tunnel Book, Food Truck) up into Units 2/12 in the UNIT GUIDES doc and
  added Festival of Arts Submission to Unit 2. `CURRICULUM` hasn't been regenerated for that yet.

## UNIT GUIDES Google Doc (filled Sep 28, 2026)
Google Doc **UNIT GUIDES** (Drive: `The Library/Educator/teacher_book/ramhaus/`,
id `1nRdwH9gzSa28y3aqIjDO2Qss1KrGboYcNqXNJF6yIXA`). Edit it **in place with the Google Docs connector**.
Zach chose this over a second doc; if the connector is missing, stop and ask, and don't create a copy.

**Structure: one tab per page, all top-level.** `SAMPLE ONE` (last year's Unit 5, left untouched), then
`---DRAW PAINT 1---`, Units 1–4, `---DRAW PAINT 2---`, Units 5–10, `---DRAW PAINT 3---`, Units 11–14,
`---DRAW PAINT 4---`, Units 15–20. Each DRAW PAINT tab has a title, a short semester overview, and a 5-column
at-a-glance table (Unit · Tier 1 · Tier 2 · Tier 3 · Wild Card).
Each unit tab copies the sample: TITLE heading, OVERVIEW, PROJECT LIST as a 6×2 zigzag table (merged description
cells; tier colors yellow `#FFF2CC`, blue `#C9DAF8`, red `#F4CCCC`), checkbox project names (bold 10pt, indent 18/36),
8pt descriptions (indent 36/36), then a WILD CARD list under the table. Deadlines read `DEADLINE: TBD`.
Suggestions carry a small italic "(suggested)" after the name. Zach removes the label when he keeps one.
API gotchas learned doing it: apply `namedStyleType` before run styles (it wipes them), and create checkbox bullets
*before* indenting, because Docs reads an existing indent as a deeper list level.
One correction to the snapshot: "Barton Morris" is written as **Burton Morris** (the Pop artist).

**Section mapping:** DP1 = Units 1–4 (intro, semester 1) · DP2 = Units 5–10 (intro, semester 2) ·
DP3 = Units 11–14 (advanced, semester 1) · DP4 = Units 15–20 (advanced, semester 2).
Each section starts with a project overview (every unit's T1/T2/T3/Wild Card at a glance), then one guide per unit.

**Every unit guide copies the sample's format exactly:** `UNIT n: NAME` · **OVERVIEW** (3–4 sentences, second
person, ending on what the student will be able to do) · **PROJECT LIST** table:
Tier 1 – Skill Builders (1–2 days each · 2 pts each) · Tier 2 – Practice Projects (4–6 days · **4 pts each**, raised from 3 on Sep 28) ·
Tier 3 – Major Project (1–2 weeks · 8 pts; **exactly one per unit**, and **no master studies** anywhere, Zach's rule
for this school year, set Sep 28). Each project gets a **BOLD CAPS NAME** plus a one-sentence description.
Add a Wild Card line per unit. **Deadlines: TBD** (Zach's call, for now).
Advanced units (11–20) push harder than their intro partners (the "+" worksheets); their T3 is more open-ended.
Zach's 3 N's arc (Teacher Book syllabus): T1 Narrative, T2 Novelty, T3 Nuance.

**Rule for empty slots:** fill them with suggested projects that fit the medium and level, and **label each
one "(suggested)"** so Zach can tell them from his own plan. Tiers 1 and 2 get 2–4 projects each; Tier 3 gets one.

**Zach's plan** (from his Aug 26 snapshot; Claude settled the lines the screenshot scrambled, and Zach approved):

| Unit | T1 | T2 | T3 | Wild Card |
|---|---|---|---|---|
| 1 Pencil | Pencil Intro Worksheet · Value Practice · Shading with Forms | Mad Scientist Light Logic · Extruding 101 | 1 Point Perspective Room | Tunnel Book · Food Truck |
| 11 Adv Pencil | Pencil Intro Worksheet+ · Advanced Gradients | Fruit Studies · Constructing + Editing Form · Cast Shadow Studies | Surrealist Forms Landscape | Tunnel Book · Food Truck |
| 2 Pen & Ink | Pen + Ink Intro Worksheet · Pen Shading Techniques · Line Quality + Line Weights | Contour Line Hands · Zen Doodle w/ Emphasis | Weighted Contour Line Still Life Drawing | Inktober Sketchbook · Halloween Masks |
| 12 Adv Pen & Ink | Pen + Ink Intro Worksheet+ · Pen Shading Techniques · Line Quality + Line Weights | Contour Line Forms/Objects · Ink Wash Blockout / Pen Texture | Ink Wash (Sumi-e) | Inktober Sketchbook · Halloween Masks |
| 3 Tempera | Tempera Intro Worksheet · Color Theory Worksheet | Blending Tubes (Smooth + Segmented) · Sparkmatik Blobs · Impossible Shape Painting · 2D Mecca Chameleon | Burton Morris Product Painting | Digital Painting (TBD) · Disco Ball Painting |
| 13 Acrylic | Acrylic Intro Worksheet · Color Theory / Value Scales Worksheet+ | That's a Wrap! · Sparkmatik Blobs · 3D Mecca Chameleon | Candy Box | Digital Painting (TBD) · Vector Painting |
| 4 Water Color | Water Color Worksheet | Object Study Painting | Urban Sketching Final | Holiday Project (TBD) |
| 14 Adv Water Color | Water Color Worksheet+ | Sweet Treats Painting (layered watercolor + colored pencil details) · Still Life Practice | Urban Sketching Final | Holiday Project (TBD) |
| 5 Colored Pencil | Colored Pencil Intro Worksheet | Koons Dog | Half Face Celeb (Color Edition) | — |
| 15 Adv Colored Pencil | Colored Pencil Intro Worksheet+ | Colored Pencil Candy Drawing | Full Face Celeb (Color Edition) | — |
| 6 Charcoal | Charcoal Intro Worksheet | Charcoal Water Droplet · Still Life Practice | Figure Drawing | — |
| 16 Adv Charcoal | Charcoal Intro Worksheet+ | Still Life Practice · Tim Burton Portrait | Figure Drawing | — |
| 7 Pastel / 17 Adv Pastel | Intro Worksheet / Intro Worksheet+ | — | — | — |
| 8 Scratchboard / 18 Lino Prints | Intro Worksheet / Intro Worksheet+ | — | Scratchboard Animal / Lino Block Print | — |
| 9 Animation / 19 Adv Animation | Intro Worksheet / Intro Worksheet+ | — | — | — |
| 10 Masterpiece / 20 Masterpiece | Intro Worksheet / Intro Worksheet+ | — | — | — |

"—" means empty, so fill it with suggestions. Animation (9/19) can tie into Raminations (Rammy, short animated lessons).
Tie-breaks Claude made (Zach can override): Tim Burton Portrait → U16 T2 · Sweet Treats → U14 T2 ·
Koons Dog → U5 · Candy Drawing → U15 · Burton Morris → U3 T3 · 3D Mecca Chameleon → U13 T2 ·
2D Mecca Chameleon → U3 T2 (moved from T3 to keep one T3; it mirrors the 3D chameleon, a T2 in U13).
Tier 3 picks for units the snapshot left empty (all still labeled suggested): U7 Bold Still Life · U17 Expressive Color
Composition · U9 10-Second Short · U19 Animated Short · U10 and U20 Final Masterpiece. The master-study T2s were swapped
for Composition Study (U10) and Layered Stroke Study (U17).
The old project banks (from old boards) and the old Unit 1 steps were deleted from the app on Sep 28; they're in git
history (`git show a44fbfd:index.html`, search "PROJECT BANK").
When editing later, re-read the doc and check every unit keeps its three tiers plus wild card, exactly one Tier 3, and each suggestion stays labeled.
`SAMPLE ONE` is last year's page and still shows the old rules (MASTER STUDY [BANKSY], Tier 2 at 3 pts); leave it unless Zach asks.
