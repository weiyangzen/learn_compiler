# Research: sources/llvm-project/clang/test/Lexer/case-insensitive-system-include.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/case-insensitive-system-include.c`
Purpose: targeted test that system-path mismatches can warn when `-Wnonportable-system-include-path` is enabled. Important symbols/config: includes `"CASE-INSENSITIVE-INCLUDE.H"` from an `-isystem` directory and expects a fix-it. Dependencies/integration: same path normalization engine as the user-include tests, but with a different warning gate. Risks/study notes: demonstrates policy separation, not a different resolver.
