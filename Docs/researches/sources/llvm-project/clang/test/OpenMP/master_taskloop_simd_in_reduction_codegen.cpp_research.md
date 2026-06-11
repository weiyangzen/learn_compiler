# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_in_reduction_codegen.cpp

Source group: `group-005881-b38a8dcba1bc`
Grouped report: `Docs/researches/groups/group-005881-b38a8dcba1bc_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_simd_in_reduction_codegen.cpp`
- Purpose: LLVM IR regression for `#pragma omp master taskloop simd in_reduction(...)` nested inside `taskgroup task_reduction(...)`, with both full OpenMP lowering (`CHECK1`) and `-fopenmp-simd` fallback (`CHECK3`), plus PCH coverage.
- Important symbols: `S` exercises class construction/copy/destruction and overloaded `operator+`; `main` builds nested taskgroups over scalar, float, fixed array, and VLA reductions; generated helpers `.red_init*`, `.red_comb*`, `.red_fini.`, `main.omp_outlined`, `.omp_task_entry.`, and `.omp_task_privates_map.` are the main lowering targets.
- Dependencies/configuration: relies on `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_fork_call`, `__kmpc_taskloop`, `__kmpc_task_reduction_get_th_data`, `__kmpc_threadprivate_cached`, and LLVM stack/save restore intrinsics; `CHECK3` asserts those runtime calls disappear under `-fopenmp-simd`.
- Integration role: validates that Clang wires outer `task_reduction` descriptors into the outlined master region and taskloop task, including special handling for class arrays and VLA element counts.
- Risks/study notes: highly ABI-sensitive and brittle by design because it matches task struct sizes, field ordering, helper emission, and destructor loops; useful for studying how task reductions are represented as `kmp_taskred_input_t` arrays and how `simd`-only mode degrades to a plain loop.
