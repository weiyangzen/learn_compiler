# Research: sources/llvm-project/clang/test/DebugInfo/KeyInstructions/builtin.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/KeyInstructions/builtin.c`
Purpose: exercises key-instruction grouping for many builtins: stack allocation, matrix store, memory intrinsics, and value-truncating memset. Important symbols are `__builtin_alloca*`, matrix `mat`, arrays `f4/f8`, global `v`, and atom groups `1..16`. Integration is builtin lowering with grouped backup vs primary instructions; risk is intrinsic selection/canonicalization changes.
