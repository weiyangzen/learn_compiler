# Research: sources/llvm-project/clang/test/Driver/android-ndk-standalone.cpp

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/android-ndk-standalone.cpp`
Purpose: validates header and library search paths for an Android NDK-style standalone toolchain with libc++ or libstdc++, including multilib selection for ARM/Thumb/ARMv7/AArch64/x86. Important dependencies are `%S/Inputs/basic_android_ndk_tree` and numerous `CHECK-*` path assertions. Integration role: major regression suite for Android GCC-toolchain-derived search logic. Risks are path-layout and multilib-order brittleness.
