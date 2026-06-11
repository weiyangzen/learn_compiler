# Research: sources/llvm-project/clang/test/Lexer/Inputs/pedantic-macro-interplay.h

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/Inputs/pedantic-macro-interplay.h`
Purpose: fixture for interaction between `deprecated` and `restrict_expansion` pragmas. Important symbols/config: defines `UNSAFE_MACRO` and `UNSAFE_MACRO_2`, then applies pragmas in opposite orders with `not-expected-warning` annotations. Dependencies/integration: imported by pedantic diagnostic tests to ensure pragma ordering does not spuriously warn at declaration time. Risks/study notes: ordering-sensitive metadata stacking is the key behavior.
