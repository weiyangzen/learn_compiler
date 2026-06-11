# Research: sources/llvm-project/clang/www/analyzer/scan-build.html

Source group: `group-006138-49acd5dd3ba0`
Grouped report: `Docs/researches/groups/group-006138-49acd5dd3ba0_research.md`

## `sources/llvm-project/clang/www/analyzer/scan-build.html`
- Purpose: deprecation/redirect stub for moved `scan-build` documentation.
- Important structure/config: uses three redirect mechanisms at once: canonical link, `meta http-equiv="refresh"`, and inline JS `window.location=...`; it also shows a visible deprecation warning that mentions removal in release `21.0`.
- Dependencies / integration: depends on `content.css`, `menu.css`, `scripts/menu.js`, and SSI menu include, though the redirect means users usually leave immediately.
- Risks / study notes: content is intentionally minimal and not the real documentation source anymore. The redundant redirect strategy improves compatibility but means any in-page JS/menu behavior is effectively irrelevant.
