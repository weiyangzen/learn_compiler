# Research: sources/llvm-project/clang/test/OpenMP/taskloop_strict_modifier_ast_print.cpp

Source group: `group-005984-0967e645b06a`
Grouped report: `Docs/researches/groups/group-005984-0967e645b06a_research.md`

## `sources/llvm-project/clang/test/OpenMP/taskloop_strict_modifier_ast_print.cpp`
- Purpose: AST-print and PCH round-trip test for OpenMP 5.1 `strict:` modifiers on `grainsize` and `num_tasks` in `taskloop` families.
- Important symbols/config: `tmain<T,N>` and `main` cover standalone `taskloop`, `masked taskloop`, `master taskloop`, and `... simd` combined forms; `// CHECK` lines require exact reproduction of `grainsize(strict: N)` / `num_tasks(strict: argc)` syntax and clause ordering.
- Integration/risk/study notes: depends on `-fopenmp-version=51`, `-ast-print`, and `FileCheck`; the main risk is printer formatting drift, so this file is best read as a canonical print-form contract for new strict-modifier AST support.
