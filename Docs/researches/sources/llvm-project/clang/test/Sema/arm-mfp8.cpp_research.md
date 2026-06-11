# Research: sources/llvm-project/clang/test/Sema/arm-mfp8.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-mfp8.cpp`
Comprehensive negative C++ test for `__mfp8` and `mfloat8` vector types without FP8 support. It rejects scalar casts, arithmetic, increments, mixed operations with `char`, and vector arithmetic for SVE/NEON `mfloat8` types, while also checking truncation diagnostics for SVE mixed-type ops. Study note: this file is about language/operator surface, not ACLE intrinsics.
