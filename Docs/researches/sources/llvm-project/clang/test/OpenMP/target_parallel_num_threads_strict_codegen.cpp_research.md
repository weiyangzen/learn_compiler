# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_strict_codegen.cpp

Source group: `group-005940-43c13c4ee84b`
Grouped report: `Docs/researches/groups/group-005940-43c13c4ee84b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_num_threads_strict_codegen.cpp`
- Purpose: IR/codegen regression test for OpenMP 6.0 `num_threads(strict: ...)` on `parallel` and `target parallel`, covering host emission, device emission, PCH reuse, and `-fopenmp-simd` no-runtime behavior.
- Important symbols/configuration: `ftemplate`, `fstatic`, `S1::r1`, and `bar` exercise constant, variable, expression, and templated thread counts; RUN lines split PPC64LE vs i386 and host vs `-fopenmp-is-target-device`.
- Dependencies/integration: verifies lowering to `__kmpc_push_num_threads_strict`, `__kmpc_fork_call`, `__tgt_target_kernel`, offload descriptors, and host fallback stubs; device-side checks also validate context packing/unpacking from host IR.
- Risks/study notes: extremely brittle by design because checks depend on emitted IR shape, pointer width, region line numbers, and runtime ABI details; useful study points are severity/message encoding in `__kmpc_push_num_threads_strict` calls and the contrast between ordinary host IR, offload launch IR, and target-device context-based entrypoints.
