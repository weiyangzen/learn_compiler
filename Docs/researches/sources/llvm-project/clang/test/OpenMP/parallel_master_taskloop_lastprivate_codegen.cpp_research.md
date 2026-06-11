# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_lastprivate_codegen.cpp

Source group: `group-005901-ebd7382feca6`
Grouped report: `Docs/researches/groups/group-005901-ebd7382feca6_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_lastprivate_codegen.cpp`
- Purpose: codegen regression for `#pragma omp parallel master taskloop lastprivate(...)`, covering scalar, array, class, VLA, loop-index, lambda, and Blocks cases, plus `-fopenmp-simd` no-runtime fallback.
- Important symbols/config: template `S<T>`, `tmain<T>()`, `main()`, `array_func`, `loop`; macro modes `LAMBDA`, `BLOCKS`, `ARRAY`, `LOOP`; many `RUN:` lines also verify PCH reuse and Darwin x86_64 IR shape.
- Dependencies: Clang OpenMP lowering, LLVM IR intrinsics (`llvm.memcpy`, `llvm.memset`, `llvm.experimental.noalias.scope.decl`), and libomp entrypoints such as `__kmpc_fork_call`, `__kmpc_master`, `__kmpc_taskgroup`, `__kmpc_omp_task_alloc`, `__kmpc_taskloop`, `__kmpc_end_master`.
- Integration role: checks that taskloop lowering builds capture structs, allocates task objects with private storage, emits `.omp_task_privates_map`, `.omp_task_entry`, `.omp_task_dup`, destructor helpers, and performs lastprivate copy-back only on the logical-last task chunk.
- Risks: highly brittle to IR naming/layout, task struct packing, alignment, or metadata changes; duplicate entries in `lastprivate(...)` intentionally stress canonicalization and could be easy to regress.
- Study notes: compare normal vs template instantiations to see alignment-sensitive private layout; the `lastprivate` path differs from `private` by mapping private addresses plus end-of-task copy-out guarded by `DOTLITER`; `-fopenmp-simd` runs assert that no `__kmpc`/`__tgt` calls are emitted.
