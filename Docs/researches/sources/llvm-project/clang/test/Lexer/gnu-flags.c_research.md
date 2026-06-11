# Research: sources/llvm-project/clang/test/Lexer/gnu-flags.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/gnu-flags.c`
Purpose: warning-group routing test for GNU extensions. Important symbols/config: variadic macro `#define efoo(format, args...) foo(format , ##args)` and `#line 0`; `RUN` lines verify global `-Wgnu` vs granular `-Wgnu-zero-variadic-macro-arguments` / `-Wgnu-zero-line-directive` toggles. Dependencies/integration: diagnostic-group plumbing rather than parsing correctness alone. Risks/study notes: intentionally warns only under selected configurations.
