# Research: sources/llvm-project/clang/test/CodeGen/pragma-visibility.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-visibility.c`
Purpose: checks `#pragma GCC visibility push/pop` interactions with definitions and explicit `visibility("default")` overrides. Important symbols are globals `x`, `y`, `z` and functions `f`, `g`; dependency is Darwin visibility lowering. Integration role: validates translation of pragma-scoped default visibility into IR linkage visibility; risk is order-sensitive but small.
