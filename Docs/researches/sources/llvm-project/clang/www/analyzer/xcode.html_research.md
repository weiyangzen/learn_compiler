# Research: sources/llvm-project/clang/www/analyzer/xcode.html

Source group: `group-006138-49acd5dd3ba0`
Grouped report: `Docs/researches/groups/group-006138-49acd5dd3ba0_research.md`

## `sources/llvm-project/clang/www/analyzer/xcode.html`
- Purpose: deprecation/redirect stub for moved Xcode analyzer documentation.
- Important structure/config: mirrors `scan-build.html` with canonical URL, meta refresh, inline JS redirect, visible deprecation notice, and fallback link to the new docs.
- Dependencies / integration: depends on `content.css`, `menu.css`, `scripts/menu.js`, and SSI menu include, but the redirect is the real behavior.
- Risks / study notes: this page is only a compatibility bridge. Like `scan-build.html`, the duplicated redirect methods are deliberate for broad browser behavior, but the file should not be treated as authoritative documentation going forward.
