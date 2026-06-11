# Research: sources/llvm-project/clang/www/analyzer/scripts/expandcollapse.js

Source group: `group-006138-49acd5dd3ba0`
Grouped report: `Docs/researches/groups/group-006138-49acd5dd3ba0_research.md`

## `sources/llvm-project/clang/www/analyzer/scripts/expandcollapse.js`
- Purpose: client-side UI helper that clips tall table-cell content and adds expand/collapse controls for analyzer docs pages with long examples.
- Important symbols/configuration: globals `CLIP_HEIGHT`, `EXPANDER_HEIGHT`, `imgPath`, and `CellsInfo`; functions `getCellIdx()`, `getCellInfo()`, `initExpandCollapse()`, `isElemTopVisible()`, and `expandCollapse()`. Grouping is row-based: all expandable cells in the same table row share height changes.
- Dependencies / integration: expects HTML with table rows containing `div.expandable` content and image assets under `./images/expandcollapse/`. `potential_checkers.html` explicitly initializes it via `body onload`.
- Risks / study notes: this is old DOM code with inline style mutation, `with (...)` usage, `innerHTML` rewrites, and browser-era hacks noted for Opera/IE. Rewriting `innerHTML` destroys any child listeners/state, hard-coded pixel heights make layout brittle, and the code assumes stable ID conventions (`identifier_group_cell`) plus static page content.
