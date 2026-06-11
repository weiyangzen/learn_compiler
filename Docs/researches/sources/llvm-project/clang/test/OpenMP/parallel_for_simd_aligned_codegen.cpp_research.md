# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_aligned_codegen.cpp

Source group: `group-005895-e4df70b3fa66`
Grouped report: `Docs/researches/groups/group-005895-e4df70b3fa66_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_aligned_codegen.cpp`
Purpose: codegen test for `#pragma omp parallel for simd aligned(c)`.

Important symbols/configuration: `foo(float *c)` is intentionally minimal; FileCheck verifies that the outlined function emits `llvm.assume` with 16-byte alignment for `c`, then lowers the combined `parallel for simd` loop with the expected runtime calls and vector-access-group metadata.

Dependencies/integration: depends on combined-directive lowering, alignment-clause translation to IR assumptions, and loop metadata generation.

Risks/study notes: small but ABI-relevant. The key behavior is that `aligned(c)` becomes an IR alignment assumption on the loaded pointer in the outlined region.
