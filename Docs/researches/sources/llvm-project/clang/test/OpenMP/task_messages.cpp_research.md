# Research: sources/llvm-project/clang/test/OpenMP/task_messages.cpp

Source group: `group-005980-d945de2391bf`
Grouped report: `Docs/researches/groups/group-005980-d945de2391bf_research.md`

## `sources/llvm-project/clang/test/OpenMP/task_messages.cpp`
- Purpose: broad umbrella diagnostic test for the `task` directive itself: placement, invalid tokens, label/goto/return control flow, data-sharing defaults, nested tasks, reductions, `untied`, `mergeable`, VLA restrictions, and OpenMP 5 `detach`.
- Important configuration: version-split runs for 4.5 vs 5.0, plus `OMP51` cases, across `-fopenmp` and `-fopenmp-simd`.
- Symbols/dependencies: classes `S`/`S1`, `omp_event_handle_t`, static globals `x`/`y`, template `foo<T>`, and many nested `parallel`/`for`/`task` combinations.
- Integration role: acts as a central Sema regression suite for task-region legality, data-sharing inheritance, reduction restrictions, and new-clause compatibility.
- Risks/study notes: this is the highest-surface-area task diagnostic file; it is the best starting point for overall task semantic rules before diving into clause-specific tests.
