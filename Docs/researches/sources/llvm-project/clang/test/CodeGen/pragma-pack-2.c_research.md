# Research: sources/llvm-project/clang/test/CodeGen/pragma-pack-2.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-pack-2.c`
Purpose: checks packed layout when fields also have explicit `aligned(8)` attributes, across 32-bit and 64-bit Darwin. Important symbols are `s0`, `s1`, globals `a`, `b`; dependencies are target data layout and pack(4) interaction with field alignment. Integration role: ensures combined explicit alignment and packing rules are preserved in IR type layout; risk is ABI-specific.
