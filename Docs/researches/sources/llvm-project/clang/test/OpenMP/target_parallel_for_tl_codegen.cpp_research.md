# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_for_tl_codegen.cpp

Source group: `group-005936-897e184d3fe7`
Grouped report: `Docs/researches/groups/group-005936-897e184d3fe7_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_for_tl_codegen.cpp`
- Purpose: LLVM IR codegen test for `thread_limit(2)` on `#pragma omp target parallel for` under OpenMP 5.1.
- Important symbols/config: `thread_limit_target_parallel_for`; FileCheck asserts task creation, outlined parallel-for helper emission, static loop runtime calls, and `__kmpc_set_thread_limit` placement in `.omp_task_entry.`.
- Dependencies: same runtime layer as the simd variant, but without the extra simd loop metadata/access-group expectations.
- Integration role: acts as the non-simd counterpart to the simd test, ensuring the thread-limit lowering rule is enforced consistently across combined target-parallel-for constructs.
- Risks/study notes: duplicated structure with the simd file is intentional; regressions may hit one construct family but not the other, so both need to exist despite similar IR.
