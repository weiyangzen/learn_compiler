# Research: sources/llvm-project/clang/test/OpenMP/target_teams_depend_codegen.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_depend_codegen.cpp`
- Purpose: codegen test for `depend(...)`, `nowait`, `if`, and `device(...)` handling on `target teams`, with both host-side task construction and target-side outlined entry generation.
- Important configuration: host and target-device runs for 32-bit and 64-bit triples, PCH coverage, and `-Wno-vla` because VLAs (`bn`, `cn`) are intentionally used; SIMD-only runs assert no runtime/offload lowering.
- Important symbols: template `TT<tx,ty>` supplies an aggregate mapping case; `foo(int n)` has three target regions covering `depend(in/out/inout)`, `nowait`, `if(a)`, `firstprivate(global)`, static locals, VLA/array-section dependencies, and explicit device selection via `global + a`.
- IR expectations: checks target runtime calls such as `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_taskwait_deps_51`, and `__tgt_target_kernel`; verifies different task record sizes on 32/64-bit, constructed depend-info arrays, fallback host execution paths, and helper outlined functions `[[HVT0]]`, `[[HVT1]]`, `[[HVT2]]`.
- Dependencies/integration: exercises Sema-to-CodeGen lowering for OpenMP task dependency ABI, target task packaging, base-pointer/pointer arrays for mapping, and fallback host execution when offload fails or `if(0)` disables it.
- Risks: highly coupled to runtime ABI structure sizes, field ordering, and exact lowering strategy; architecture-specific checks make it sensitive to pointer-size or ABI refactors.
- Study notes: this file is one of the better references for how `target teams` is implemented as task-based runtime work on the host, including the split between synchronous fallback and asynchronous target-task submission.
