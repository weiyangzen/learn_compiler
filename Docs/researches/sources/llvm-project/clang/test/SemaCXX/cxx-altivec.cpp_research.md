# Research: sources/llvm-project/clang/test/SemaCXX/cxx-altivec.cpp

Source group: `group-006067-3cd8692bf53d`
Grouped report: `Docs/researches/groups/group-006067-3cd8692bf53d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx-altivec.cpp`
Purpose: one-line target-specific attribute test for PowerPC AltiVec. A struct containing `__vector float` is annotated with duplicated `vecreturn`, and Clang must reject the repeated attribute. Integration role is attribute sema on an ABI-specific vector feature path.
