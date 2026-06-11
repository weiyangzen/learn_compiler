# Research: sources/llvm-project/clang/test/OpenMP/loop_bind_codegen.cpp

Source group: `group-005877-778558911cdd`
Grouped report: `Docs/researches/groups/group-005877-778558911cdd_research.md`

## `sources/llvm-project/clang/test/OpenMP/loop_bind_codegen.cpp`
- Purpose: codegen regression test for OpenMP 5 `loop bind(parallel|teams|thread)` in enclosed and orphan forms.
- Important symbols/config: functions `parallel_loop`, `parallel_loop_orphan`, `teams_loop`, `thread_loop`, `thread_loop_orphan`; checks for runtime entry points such as `__kmpc_fork_call`, `__kmpc_fork_teams`, `__kmpc_for_static_init_4`, `__kmpc_for_static_fini`, and barriers.
- Integration/risk/study notes: maps binding kinds to different runtime lowering patterns; orphan `bind(parallel)` becomes a static-for in the current thread, while `bind(thread)` stays purely local.
