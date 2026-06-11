# Research: sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_ast_print.cpp

Source group: `group-005899-6ae3b5b1710e`
Grouped report: `Docs/researches/groups/group-005899-6ae3b5b1710e_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_master_taskloop_ast_print.cpp`
- **Purpose:** AST printer regression test for `parallel master taskloop` syntax preservation and canonical formatting.
- **Important symbols/configuration:** `-ast-print` plus PCH replay; template `tmain<T, N>` and `main` cover `taskgroup`, `task_reduction`, `reduction(task, ^: c)`, `if(taskloop: ...)`, `if(parallel: ...)`, `default`, `untied`, `priority`, `grainsize`, `num_tasks`, `collapse`, `mergeable`, `nogroup`, `cancel`, and `cancellation point`.
- **What it validates:** Printed pragmas keep clause spelling/order in expected normalized form, and loop nests/body structure survive AST round-trip.
- **Dependencies:** Clang AST printing, OpenMP clause AST nodes, template instantiation, and PCH serialization/deserialization.
- **Integration role:** Guards the user-visible/reproducer-facing printer for composite `parallel master taskloop` constructs, including task reductions and cancellation directives.
- **Risks / study notes:** Formatting-sensitive rather than semantics-heavy. Useful for learning which clauses are attached to `parallel master taskloop` versus surrounding `taskgroup`.
