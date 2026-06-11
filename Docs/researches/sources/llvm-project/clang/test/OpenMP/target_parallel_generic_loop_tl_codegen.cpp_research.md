# Research: sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_tl_codegen.cpp

Source group: `group-005937-15007fe5763f`
Grouped report: `Docs/researches/groups/group-005937-15007fe5763f_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_parallel_generic_loop_tl_codegen.cpp`
- Purpose: OpenMP 5.1 codegen test for `thread_limit` on `target parallel loop`, specifically verifying that thread-limit setup happens in the generated task entry before invoking the offload function.
- Important symbols/configuration: `thread_limit_target_parallel_loop()` contains a single `#pragma omp target parallel loop thread_limit(2)`. RUN lines cover normal compilation and PCH round-trip with `-fopenmp-version=51`.
- Dependencies visible here: checks expect task-based lowering on the host using `__kmpc_omp_task_alloc`, `__kmpc_omp_task_begin_if0`, `.omp_task_entry.`, and crucially `__kmpc_set_thread_limit` before the offloading helper call; loop execution still uses `__kmpc_fork_call` and `__kmpc_for_static_init_4`.
- Integration role: validates a specific lowering order guarantee for OpenMP 5.1 semantics, showing that a `target parallel loop` is wrapped in an implicit task and that thread-limit state is established in the task context before the outlined target region runs.
- Risks: this is tightly coupled to the current task-based lowering strategy and exact helper sequencing; any refactor that moves `thread_limit` handling elsewhere will require synchronized test updates.
- Study notes: the interesting part is not the loop body, which is empty, but the host scaffolding. The test demonstrates that `thread_limit` affects the enclosing task entry path rather than the loop outlined function directly.
