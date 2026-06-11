# Research: sources/llvm-project/clang/test/Lexer/Inputs/unsafe-macro.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/unsafe-macro.h`
Purpose: pragma-parse and annotation fixture for `#pragma clang restrict_expansion`. Important symbols/config: covers syntax errors, missing macros, marking `UNSAFE_MACRO` / `UNSAFE_MACRO_2`, and a malformed `#pragma clang deprecated(UNSAFE_MACRO`. Dependencies/integration: imported by tests that later consume those marked macros. Risks/study notes: verifies both pragma parser diagnostics and note attachment points.
