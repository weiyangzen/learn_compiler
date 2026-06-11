# Research: sources/llvm-project/clang/test/CodeGen/2003-07-22-ArrayAccessTypeSafety.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-07-22-ArrayAccessTypeSafety.c`
Purpose: verifies array indexing and commuted indexing avoid unsafe bitcasts. Important config is grep-based `not grep bitcast`; key code is `array[N] = N[array] = 33;`; study note is pointer arithmetic should remain typed.
