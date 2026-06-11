# Research: sources/llvm-project/clang/test/Lexer/11-27-2007-FloatLiterals.c

Source group: `group-005835-295658e31750`
Grouped report: `Docs/researches/groups/group-005835-295658e31750_research.md`

## `sources/llvm-project/clang/test/Lexer/11-27-2007-FloatLiterals.c`
Purpose: lexer / constant-emission regression test for decimal and extreme hex float literals. Important symbols/config: `F`, `D`, `F2`, `D2` validate leading-zero decimals, and `F3 = 0xFp100000000000000000000F` expects `+inf` in LLVM IR. Dependencies/integration: `-emit-llvm | FileCheck` inspects emitted constants, so this couples lexer parsing to semantic constant folding and IR printing. Risks/study notes: oversized exponent handling and octal-looking decimal forms are the edge cases.
