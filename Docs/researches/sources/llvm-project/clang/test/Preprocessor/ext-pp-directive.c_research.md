# Research: sources/llvm-project/clang/test/Preprocessor/ext-pp-directive.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/ext-pp-directive.c`
Purpose: checks extension/compatibility diagnostics for `#elifdef`, `#elifndef`, and `#warning` in pre-C23 C and pre-C++23 C++. Important symbols/configuration: distinct verify prefixes for pedantic and compatibility warnings. Dependencies: directive parsing plus standard-version diagnostic policy. Integration role: complements semantic tests by locking warning categories/messages for new directives. Risks: warning policy changes affect many expectations. Study notes: also verifies `#warning foo` emits both extension notice and payload text.
