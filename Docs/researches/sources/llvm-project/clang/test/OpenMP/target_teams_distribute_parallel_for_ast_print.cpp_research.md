# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_ast_print.cpp

Source group: `group-005947-dbdee36c466d`
Grouped report: `Docs/researches/groups/group-005947-dbdee36c466d_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_ast_print.cpp`
- Purpose: AST-printing regression for `#pragma omp target teams distribute parallel for`, ensuring pretty-print stability across OpenMP 5.0 vs 5.1, PCH replay, and `-fopenmp-simd`.
- Important symbols/config: uses `S`, template base `S7<T>`, derived `S8`, and template `tmain<T,N>()`; clauses exercised include `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `allocate`, `uses_allocators`, `collapse`, `order(concurrent)` vs `order(unconstrained: concurrent)`, and `reduction(task,+:argc)`.
- Dependencies/integration: tied to Clang AST printer normalization rather than diagnostics/codegen; `CHECK` lines verify canonical printed forms like `this->a`, spacing/comma normalization, and version-specific order-clause spelling.
- Risks/study notes: printer tests are fragile because even formatting-only AST-print changes will fail; good study material for how dependent-base members are printed in OpenMP clauses and how OpenMP 5.1 extends the `order` syntax.
