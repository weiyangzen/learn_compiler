# Research: sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vshlc.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-mve-intrinsics/vshlc.c`
- Purpose: Tests MVE shift-left-with-carry intrinsics, including pointer-carried state updates and predicated variants.
- Important symbols/config: `test_vshlcq_{s,u}{8,16,32}` and `_m_` forms; immediate shift amounts vary per test and are checked as constants; target uses `+mve` rather than `+mve.fp`.
- Dependencies: `<arm_mve.h>`; `llvm.arm.mve.vshlc.*` and `llvm.arm.mve.vshlc.predicated.*`; explicit `load`/`store` around the `uint32_t *b` carry operand; predicate conversion intrinsics for masked cases.
- Integration role: Confirms Clang models the intrinsic as returning `{ i32, vector }`, writes the carry-out back through the pointer, and extracts the vector result correctly.
- Risks: Pointer side effects are central; any ABI or aliasing change around how `b` is treated would break these tests. The tests hard-code constant shift counts but do not explore invalid/immediate-boundary behavior.
- Study notes: This file is a good example of an intrinsic lowered to an aggregate return plus memory update, not a plain vector result.
