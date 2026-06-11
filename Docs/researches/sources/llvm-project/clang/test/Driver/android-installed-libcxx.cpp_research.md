# Research: sources/llvm-project/clang/test/Driver/android-installed-libcxx.cpp

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/android-installed-libcxx.cpp`
Purpose: tests libc++ header discovery relative to the Clang installation directory on Android, requiring an Android-specific include subdirectory before it is used, and preferring versioned target directories when available. Integration role: protects installed-toolchain header search rules independent of GCC toolchain detection. Risk is path construction brittleness around target-versioned include directories.
