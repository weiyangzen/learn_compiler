# Research: sources/llvm-project/clang/test/Sema/arm-bfloat.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-bfloat.cpp`
C++ semantic test for scalar `__bf16` and NEON `bfloat16x4_t` operations. It verifies arithmetic/operator availability within same-type domains, incompatibility with `__fp16`, and vector arithmetic between BF16 and FP16 vectors when NEON is enabled; on AArch64 without BF16 the scalar type should still exist. Study note: this file distinguishes language-type availability from intrinsic-feature availability.
