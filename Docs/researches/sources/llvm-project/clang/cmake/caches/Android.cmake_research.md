# Research: sources/llvm-project/clang/cmake/caches/Android.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/Android.cmake`
Top-level Android bootstrap cache: trims enabled tools/features for a compact toolchain build, gathers optional libc++/compiler-rt arguments into `EXTRA_ARGS`, forwards `STAGE2_*` variables, then enables bootstrap into `Android-stage2.cmake`. Integration role is stage1 setup for Android-distribution builds. Risks include an apparent bug `set(APPEND EXTRA_ARGS ...)` where `list(APPEND ...)` was likely intended, which could silently drop `LLVM_BUILD_EXTERNAL_COMPILER_RT`.
