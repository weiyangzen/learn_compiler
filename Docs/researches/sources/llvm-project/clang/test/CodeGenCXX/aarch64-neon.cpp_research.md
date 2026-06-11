# Research: sources/llvm-project/clang/test/CodeGenCXX/aarch64-neon.cpp

Source group: `group-005778-9ea2b12e2ae0`
Grouped report: `Docs/researches/groups/group-005778-9ea2b12e2ae0_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/aarch64-neon.cpp`
Purpose: smoke test that `arm_neon.h` intrinsics work correctly in C++ on AArch64/NetBSD-like targets. `test_vld1_p64` checks that `vld1_p64` lowers to the expected load instruction shape. Integration role is headers plus builtin lowering; risk is C++ header compatibility or target-specific intrinsic mapping regressions.
