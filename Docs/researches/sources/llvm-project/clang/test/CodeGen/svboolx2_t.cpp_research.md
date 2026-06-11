# Research: sources/llvm-project/clang/test/CodeGen/svboolx2_t.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/svboolx2_t.cpp`
Purpose: AArch64 SVE ABI test for `__clang_svboolx2_t`. `foo` round-trips the type, `foo2` returns the result of `bar()`, and `foo3` forwards through `bar2(arg)`; expected IR shows the type coerced as `{ <vscale x 16 x i1>, <vscale x 16 x i1> }`. Risk is scalable-predicate tuple pass/return lowering drift.
