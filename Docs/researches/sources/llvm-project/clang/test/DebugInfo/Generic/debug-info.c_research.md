# Research: sources/llvm-project/clang/test/DebugInfo/Generic/debug-info.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/debug-info.c`
Purpose: miscellaneous regression bucket for historic debug-info bugs: anonymous `typeof` structs, opaque pointers, recursive structs, flexible arrays, typedefs, `__uint128_t`, vector types, and integral basic types. Important symbols include `OPAQUE/PTR`, `struct s0`, `struct foo`, `barfoo`, `foo128`, and `uint64x2_t`. Integration is broad frontend debug-type emission; risk is low individually but coverage is intentionally heterogeneous.
