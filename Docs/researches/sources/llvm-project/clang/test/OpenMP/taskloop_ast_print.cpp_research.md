# Research: sources/llvm-project/clang/test/OpenMP/taskloop_ast_print.cpp

Source group: `group-005981-7da41f098dae`
Grouped report: `Docs/researches/groups/group-005981-7da41f098dae_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_ast_print.cpp`
- Purpose: AST-print regression test for `taskloop`, covering standard clauses, `taskgroup`/`task_reduction` interaction, nested cancel/cancellation point printing, templates, and OpenMP 6.0 `threadset`/`transparent`.
- Important symbols/configuration: `tmain<T,N>` and `main()` build representative taskloop forms with `if(taskloop: ...)`, `priority`, `grainsize`, `num_tasks`, `reduction`, `in_reduction`, `allocate`, `nogroup`, `collapse`; `OMP60` block adds `threadset(omp_team|omp_pool)` and `transparent(...)` with `omp_import/export/impex`.
- Dependencies: AST printer normalization, OpenMP 6.0 syntax support, PCH serialization, FileCheck text expectations.
- Integration role: Ensures new and existing taskloop clauses reprint in canonical form and remain stable through template instantiation and PCH include flows.
- Risks: Printer formatting changes, especially around clause spacing and default arguments like `transparent`, can invalidate checks. OpenMP 6.0 additions broaden brittleness.
- Study notes: This file is a good quick index of supported taskloop syntax, including rare clauses like `transparent` and `threadset`.
