# Research: sources/llvm-project/clang/test/Driver/gcc-toolchain-rt-libs-multi.cpp

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/gcc-toolchain-rt-libs-multi.cpp`
Purpose: validates that `--gcc-toolchain` contributes runtime library paths in multilib layouts, while libstdc++ headers are only added under `-stdlib=libstdc++`. Important matrix is x86_64 vs `-m32`, and `libstdc++` vs `libc++`. Study note: compare with the non-multilib companion test to isolate 32-bit path selection.
