# Research: sources/llvm-project/clang/cmake/caches/Android-stage2.cmake

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/cmake/caches/Android-stage2.cmake`
Defines Android stage2/runtime cross-build settings for X86/ARM/AArch64, with per-target `BUILTINS_*` and `RUNTIMES_*` cache entries wired to externally provided `ANDROID_*` flags/sysroots. It configures compiler-rt/libc++/libc++abi/libunwind behavior for Android runtime packaging. Risks: heavy dependence on externally defined `ANDROID_<target>_*` variables, and an apparent typo `CMAKE_MOUDLE_LINKER_FLAGS` that may leave module linker flags unset for builtins.
