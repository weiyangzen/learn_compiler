# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_ast_print.cpp

Source group: `group-005990-7d18a0504cd5`
Grouped report: `Docs/researches/groups/group-005990-7d18a0504cd5_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_ast_print.cpp`
- Purpose: AST-printing regression for `target teams distribute parallel for`, ensuring clause normalization and pretty-print output remain stable across PCH and OpenMP 5.0 vs 5.1.
- Important symbols/configuration: `S`, `S7<T>`, and `S8` exercise member access spellings like `a`, `this->a`, `T::a`, and `S7<S>::a` inside clauses. `tmain<T,N>()` and `main()` cover plain, collapsed, reduction, `num_teams`, `thread_limit`, `copyin`, `allocate`, and OpenMP 5.1 `order(unconstrained: concurrent)` printing. `OMP51` toggles version-specific expected text.
- Dependencies: relies on `-ast-print`, FileCheck, PCH runs, and OpenMP clause AST pretty-printing. Uses `threadprivate(x)` to validate `copyin(x)` rendering.
- Integration role: acts as a front-end pretty-printer contract test rather than a semantic/codegen test. It verifies how parsed clauses are canonicalized and re-emitted, which matters for tooling, reproducibility, and AST-based regression coverage.
- Risks: formatting-sensitive by design; whitespace, clause ordering, or member-expression canonicalization changes will break checks. The duplicated `private(this->a)` output is intentional here and should not be “cleaned up” without understanding the AST printer contract.
- Study notes: compare source spellings with CHECK output, especially for dependent base members and `order(...)`. This file is useful for learning what Clang considers the canonical printed form of OpenMP combined directives and their clause lists.
