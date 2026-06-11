# Research: sources/llvm-project/llvm/lib/Support/GlobPattern.cpp

Source group: `group-006387-4405701fe0bf`
Grouped report: `Docs/researches/groups/group-006387-4405701fe0bf_research.md`

## `sources/llvm-project/llvm/lib/Support/GlobPattern.cpp`
- Purpose/integration: implements glob parsing and matching with `*`, `?`, bracket classes, escapes, and limited brace expansion.
- Key symbols/deps/risks/study notes: `expand()` builds 256-byte `BitVector` character sets; `parseBraceExpansions()` expands top-level `{a,b}` forms with a configurable `MaxSubPatterns`; `GlobPattern::create()` splits stable prefix/suffix from wildcard core and builds one or more `SubGlobPattern`s; `SubGlobPattern::match()` is a backtracking matcher over segments separated by `*`. Risks are intentionally limited syntax support: nested brace expansion is rejected, `{x}` is rejected, and `longest_substr()` explicitly punts on braces.
