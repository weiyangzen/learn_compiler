# Research: sources/llvm-project/clang/test/Lexer/Inputs/__counter__-system-header.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/__counter__-system-header.h`
Purpose: helper header for `__COUNTER__` system-header behavior. Important symbols/config: exposes direct, alias, and macro-function uses via `COUNTER_ALIAS`, `COUNTER_MACRO()`, and globals initialized from `__COUNTER__`. Dependencies/integration: included as `-isystem` input by another test to ensure diagnostics differ between system header expansion and TU use. Risks/study notes: sequence values must advance across direct and indirect macro expansion consistently.
