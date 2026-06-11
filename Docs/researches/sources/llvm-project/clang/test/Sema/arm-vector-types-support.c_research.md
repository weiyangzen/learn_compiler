# Research: sources/llvm-project/clang/test/Sema/arm-vector-types-support.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-vector-types-support.c`
Feature-availability test for vector-type attributes themselves. On M-profile without MVE, `neon_vector_type` and `neon_polyvector_type` are rejected; without SVE, `arm_sve_vector_bits` is rejected on both ARM and AArch64. Integration is front-end gating for type attributes before any intrinsic use.
