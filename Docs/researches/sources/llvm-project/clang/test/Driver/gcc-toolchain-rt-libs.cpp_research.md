# Research: sources/llvm-project/clang/test/Driver/gcc-toolchain-rt-libs.cpp

Source group: `group-005810-c31c1f5104f5`
Grouped report: `Docs/researches/groups/group-005810-c31c1f5104f5_research.md`

## `sources/llvm-project/clang/test/Driver/gcc-toolchain-rt-libs.cpp`
Purpose: simpler non-multilib form of the previous test. It ensures runtime `-L` paths come from the GCC toolchain regardless of stdlib choice, but libstdc++ headers only appear for `-stdlib=libstdc++`. Integration role: separation of runtime-library discovery from standard-library header selection.
