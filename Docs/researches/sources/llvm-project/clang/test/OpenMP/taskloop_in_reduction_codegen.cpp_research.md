# Research: sources/llvm-project/clang/test/OpenMP/taskloop_in_reduction_codegen.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_in_reduction_codegen.cpp`
- Purpose: IR codegen regression for `taskloop in_reduction` nested under `taskgroup task_reduction`, including scalar, float, class-array, and VLA reduction items.
- Important symbols/configuration: outer taskgroups establish reduction descriptors via `__kmpc_taskred_init`; inner `parallel` + `taskloop in_reduction` captures reduction descriptor pointers into outlined tasks; helper functions `.red_init*`, `.red_comb*`, `.red_fini.` encode reduction ABI for each type/category.
- Dependencies: OpenMP task-reduction runtime ABI, taskloop lowering, parallel outlining, threadprivate caching for VLA lengths, C++ ctor/dtor/copy support for `S`.
- Integration role: Confirms that `in_reduction` taskloops connect to the preexisting taskgroup reductions by passing descriptor pointers through outlined regions and task-private maps, then fetching per-thread reduction storage with `__kmpc_task_reduction_get_th_data`.
- Risks: Very sensitive to runtime ABI and helper function generation details. The nested parallel + taskloop structure makes capture layout and pointer plumbing easy to break.
- Study notes: This file is especially useful for understanding the bridge between `task_reduction` declaration time and `in_reduction` consumption time in generated IR.
