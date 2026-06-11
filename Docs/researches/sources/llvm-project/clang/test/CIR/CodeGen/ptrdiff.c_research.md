# Research: sources/llvm-project/clang/test/CIR/CodeGen/ptrdiff.c

Source group: `group-005061-9cb7958c2be6`
Grouped report: `Docs/researches/groups/group-005061-9cb7958c2be6_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/ptrdiff.c`
Purpose: tests pointer-difference lowering for raw-address subtraction and typed pointer subtraction. Important symbols are `cir.ptr_diff`, integer cast to `i32`/`u64`, and LLVM patterns `ptrtoint`, `sub`, with `sdiv exact` only for typed element-sized subtraction. Integration role: this validates the semantic split between address comparison on `void*`-loaded pointers and scaled pointer arithmetic on `int*`. Risks/study notes: the `addrcmp` case explicitly must not introduce element-size division.
