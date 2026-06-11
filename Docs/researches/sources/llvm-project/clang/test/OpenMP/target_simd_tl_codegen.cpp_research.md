# Research: sources/llvm-project/clang/test/OpenMP/target_simd_tl_codegen.cpp

Source group: `group-005942-9f88d4a4b4fb`
Grouped report: `Docs/researches/groups/group-005942-9f88d4a4b4fb_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_simd_tl_codegen.cpp`
Purpose: IR codegen test for `thread_limit` on `#pragma omp target simd` in OpenMP 5.1. It verifies host task creation and that thread-limit setup happens in the task entry before invoking the offloading function.

Important symbols/configuration:
- `// RUN:` emits LLVM IR and compares with `FileCheck`; also validates PCH replay.
- `thread_limit_target_simd()` contains:
  - `#pragma omp target simd thread_limit(2)`
  - an empty counted loop, chosen to keep IR minimal.
- `OMP51` checks assert:
  - host-side task allocation via `__kmpc_omp_task_alloc`
  - task begin/complete calls
  - internal `.omp_task_entry.` function
  - `__kmpc_set_thread_limit(..., 2)` emitted before calling the generated offload function

Dependencies/integration role:
- Depends on OpenMP lowering in Clang CodeGen and the libomp runtime entrypoints.
- Ensures ABI-level lowering shape for combined `target simd` with `thread_limit`.

Risks:
- FileCheck patterns are tightly bound to IR structure and helper naming conventions.
- Generated metadata/noalias scopes are partially checked; backend/lowering refactors may require bulk updates.

Study notes:
- The important semantic contract here is not loop vectorization; it is host task setup ordering around offload entry.
- Good example of how OpenMP combined directives can still lower through a task-entry trampoline on the host side.
