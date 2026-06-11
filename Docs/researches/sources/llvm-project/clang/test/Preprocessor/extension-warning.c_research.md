# Research: sources/llvm-project/clang/test/Preprocessor/extension-warning.c

Source group: `group-006023-feef051617d2`
Grouped report: `Docs/researches/groups/group-006023-feef051617d2_research.md`

## `sources/llvm-project/clang/test/Preprocessor/extension-warning.c`
Purpose: checks preprocessor-only pedantic extension warnings for extension keywords used after macro expansion, not merely inside macro definitions. Important symbols/configuration: `typeof` via `TY/TY1`. Dependencies: extension-warning timing relative to macro expansion. Integration role: keeps diagnostics from firing too early or too late. Risks: current FIXME notes a known gap for `TY(1)`. Study notes: documents intended behavior boundary clearly.
