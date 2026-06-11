# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-neon-vectors.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-mangle-neon-vectors.cpp`
Purpose: checks Itanium mangling for AArch64 NEON vector and polyvector builtin typedefs, including `mfloat8` forms. Each overload exists solely to force a mangled type spelling like `__Int8x8_t`, `__Poly16x4_t`, or `__Mfloat8x16_t`. This is binary-interface name coverage; risk is mangling regressions that break overload resolution across TUs/libraries.
