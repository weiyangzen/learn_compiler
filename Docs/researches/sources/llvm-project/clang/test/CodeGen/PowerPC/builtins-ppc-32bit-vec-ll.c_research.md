# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-32bit-vec-ll.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/builtins-ppc-32bit-vec-ll.c`
Purpose: broad 32-bit PowerPC coverage for AltiVec/Power8 builtins operating on `vector signed/unsigned long long`; important symbols are many `vec_*` calls in `test()` over globals `vsll*`, `vull*`, `vsc`, `vuc`, and `vbll`, with checks spanning plain IR ops, altivec intrinsics, VSX intrinsics, predicates, shuffles, and extraction; integration role is proving the 32-bit frontend exposes the full vector-`long long` API surface and lowers it consistently; risk/study note: this is a breadth test, so failures often indicate overload-resolution or type-mapping regressions rather than a single backend bug.
