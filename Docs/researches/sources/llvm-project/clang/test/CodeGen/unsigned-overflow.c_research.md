# Research: sources/llvm-project/clang/test/CodeGen/unsigned-overflow.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unsigned-overflow.c`
Purpose: validates full UBSan lowering for unsigned overflow on 32-bit and 64-bit ops, including pre/post increment. Globals `li/lj/lk` and `ii/ij/ik` plus `testlong*`/`testint*` functions check `llvm.u*with.overflow` intrinsics and handler calls; risk is missing instrumentation on increment forms or width mismatches.
