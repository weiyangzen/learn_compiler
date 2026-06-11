# Research: sources/llvm-project/clang/test/Headers/ms-intrin.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/ms-intrin.cpp`
- Purpose: Broad parse/type test for MSVC `<intrin.h>` across x86, x64, ARM, AArch64, and Arm64EC.
- Notes: Static asserts verify return and function-pointer types for control-register and MSR intrinsics, while `f()` forces inline-asm-based routines and `cpuid` helpers to parse; this is one of the main Windows header compatibility tests.
