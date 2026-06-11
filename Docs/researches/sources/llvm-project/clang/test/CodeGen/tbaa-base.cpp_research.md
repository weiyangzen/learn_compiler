# Research: sources/llvm-project/clang/test/CodeGen/tbaa-base.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa-base.cpp`
Purpose: verifies TBAA for accesses through base subobjects, including virtual inheritance. `f1`/`f2` load `A::y` through `B` and `C`, while `f3`/`f4` do the same through virtual base `A` in `D`/`E`. Risk is incorrect base-offset path computation in alias metadata.
