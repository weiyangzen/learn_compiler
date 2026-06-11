# Research: sources/llvm-project/clang/test/Lexer/__counter__-system-include.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/__counter__-system-include.c`
Purpose: verifies `__COUNTER__` diagnostics differ between system headers and user TU code across C2y / pedantic modes. Important symbols/config: multiple `RUN` lines vary `-std`, `-Wpre-c2y-compat`, `-pedantic`, `-pedantic-errors`; the system header is included via `-isystem`, then TU-local `__COUNTER__`, `COUNTER_ALIAS`, and `COUNTER_MACRO()` are used. Dependencies/integration: ties lexer/preprocessor extension diagnostics to system-header suppression rules. Risks/study notes: only the direct TU reference is expected to warn/error.
