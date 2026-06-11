# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_reduction_codegen.cpp

Source group: `group-005905-b293c461b053`
Grouped report: `Docs/researches/groups/group-005905-b293c461b053_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_simd_reduction_codegen.cpp`
- Purpose: IR regression test for reductions on `parallel master taskloop simd`, including scalar, array-section, reference, VLA, and user-declared reduction cases.
- Important symbols/configuration: `struct S` plus `#pragma omp declare reduction(+:S:omp_out.a += omp_in.a) initializer(omp_priv = omp_orig)` drive non-trivial reduction lowering. `main` reduces `sum`, `c[:n]`, reference `d`, and VLA `e`.
- Dependencies: expects OpenMP runtime calls such as `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_task_reduction_get_th_data`, and generated reduction init/fini/combiner helpers. Uses `-debug-info-kind=limited` and checks emitted `DISubprogram`s for helper routines.
- Integration role: validates task-based reduction setup for a combined parallel/master/taskloop/simd construct, especially multi-item `kmp_taskred_input_t` table construction and threadprivate access for reduction temporaries.
- Risks: this is ABI-sensitive and size-sensitive; it checks exact task allocation sizes and low-level pointer arithmetic for array-section lengths. It also assumes current treatment of threadprivate-cached accesses around reduction init/fini/combiner helpers.
- Study notes: trace the four reduction descriptors in `DOTRD_INPUT_`; they correspond to scalar float, `S` array section, reference `d`, and VLA `e`, each with distinct init/fini/combiner behavior.
