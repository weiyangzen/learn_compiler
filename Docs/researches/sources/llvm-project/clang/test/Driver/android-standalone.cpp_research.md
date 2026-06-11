# Research: sources/llvm-project/clang/test/Driver/android-standalone.cpp

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/android-standalone.cpp`
Purpose: older standalone-toolchain path test using `%S/Inputs/basic_android_tree`, validating libstdc++ include roots and sysroot/library search paths for ARM and AArch64/arm64. Integration role: complements the NDK-tree test with a simpler historical layout. Risk is that this encodes legacy toolchain structure assumptions.
