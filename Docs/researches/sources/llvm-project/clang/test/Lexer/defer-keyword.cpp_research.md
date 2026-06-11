# Research: sources/llvm-project/clang/test/Lexer/defer-keyword.cpp

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/defer-keyword.cpp`
Purpose: confirms `_Defer` is still an identifier even with `-fdefer-ts`. Important symbols/config: only `int _Defer;` and `expected-no-diagnostics`. Dependencies/integration: lexer keyword tables for the defer TS must not reserve `_Defer`. Risks/study notes: very narrow probe, likely guarding an implementation detail.
