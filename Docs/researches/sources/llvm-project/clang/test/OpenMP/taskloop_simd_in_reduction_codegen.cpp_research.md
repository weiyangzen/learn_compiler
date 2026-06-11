# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_in_reduction_codegen.cpp

Source group: `group-005983-9e87d6e8e9e6`
Grouped report: `Docs/researches/groups/group-005983-9e87d6e8e9e6_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_in_reduction_codegen.cpp`
- Purpose: IR/codegen regression test for `#pragma omp taskloop simd in_reduction(...)`, covering full OpenMP lowering and the `-fopenmp-simd` fallback path.
- Important setup: `main` nests two `taskgroup task_reduction(...)` regions, then emits `taskloop simd in_reduction(+:a) in_reduction(-:d)` inside `parallel`; struct `S` exercises class-type array reductions and destructor handling.
- Key symbols/checks: `CHECK1` validates runtime calls such as `__kmpc_taskgroup`, `__kmpc_taskred_init`, `__kmpc_fork_call`, `__kmpc_taskloop`, outlined task entrypoints, private-map helpers, and synthesized reduction init/combine/fini functions like `.red_init..5` / `.red_comb..8`.
- Dependencies: Clang OpenMP lowering, LLVM IR generation, FileCheck, and OpenMP runtime ABI types like `kmp_taskred_input_t`, `kmp_task_t`, task private mapping, and threadprivate cached reduction-size state.
- Integration role: Confirms semantic lowering from AST to runtime ABI for mixed scalar, VLA, and class-array `in_reduction` items, plus correct omission of runtime calls under `-fopenmp-simd` (`CHECK3`).
- Risks/study notes: This file is brittle by design because it locks exact IR shape, helper function synthesis, destructor ordering, and task-private plumbing; it is a good reference for how task reductions and `in_reduction` state are threaded through outlined taskloop code.
