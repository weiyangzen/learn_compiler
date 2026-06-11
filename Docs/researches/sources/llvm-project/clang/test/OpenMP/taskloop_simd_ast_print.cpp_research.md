# Research: sources/llvm-project/clang/test/OpenMP/taskloop_simd_ast_print.cpp

Source group: `group-005982-38e3558d9f95`
Grouped report: `Docs/researches/groups/group-005982-38e3558d9f95_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_simd_ast_print.cpp`
- Purpose/config: AST-print canonicalization test for `taskloop simd` clauses under OpenMP 5.0 vs 5.1, including PCH reuse.
- Important symbols/dependencies: template `tmain<T,N>` and `main` contain rich clause combinations: `task_reduction`, `allocate`, `if(taskloop:...)`, `if(simd:...)`, `priority`, `safelen`, `linear`, `aligned`, `grainsize`/`num_tasks`, `nontemporal`, and `order(concurrent)` vs `order(reproducible: concurrent)`.
- Integration/risk/study notes: guards pretty-printer round-tripping and version-specific syntax rendering, not runtime behavior; especially useful for understanding which clauses belong to taskloop, simd, or both in combined form.
