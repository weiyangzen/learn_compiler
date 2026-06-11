# Research: sources/llvm-project/clang/test/OpenMP/master_taskloop_ast_print.cpp

Source group: `group-005879-664a94caebdb`
Grouped report: `Docs/researches/groups/group-005879-664a94caebdb_research.md`

## `sources/llvm-project/clang/test/OpenMP/master_taskloop_ast_print.cpp`
Purpose: AST-printing round-trip test for `#pragma omp master taskloop` with many clauses. It ensures pretty-printing preserves clause order/spelling and nested cancel/cancellation-point directives.
Important symbols/configuration: templated `tmain`, non-template `main`, `taskgroup task_reduction`, `if(taskloop: ...)`, `priority`, `grainsize`, `num_tasks`, `reduction`, `in_reduction`, `allocate`, `collapse`, `mergeable`, and `nogroup`. FileCheck compares the printed pragma lines closely.
Dependencies/integration: covers OpenMP AST construction, printing, and PCH stability for master-taskloop directives and associated clause AST nodes. It also touches taskgroup-associated directives nested in loop bodies.
Risks/study notes: clause ordering and whitespace normalization are the main brittleness points. Useful as a concise catalog of accepted master-taskloop surface syntax.
