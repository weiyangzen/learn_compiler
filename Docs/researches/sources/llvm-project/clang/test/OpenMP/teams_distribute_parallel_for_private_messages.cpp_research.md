# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_private_messages.cpp

Source group: `group-005997-0c6284780c66`
Grouped report: `Docs/researches/groups/group-005997-0c6284780c66_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_private_messages.cpp`
Purpose: Parser/sema diagnostics test for `private(...)` on `teams distribute parallel for`, focused on malformed syntax and invalid data-sharing targets.

Important symbols/configuration: `S1` is incomplete; `S2` has `mutable` state plus static member `S2s`; `S3` is const-only; `S4`/`S5` have inaccessible default constructors; `h` is `threadprivate`; local `d`, `da`, `e`, `g`, `i`, and reference `j` drive clause legality checks. `omp_default_mem_alloc` is used to exercise bad `allocate(...)` syntax on the same directive. `expected-error`/`expected-note` annotations encode the intended diagnostics.

Dependencies: Clang verify mode and OpenMP semantic analysis. No codegen is checked. The file also depends on `-Wuninitialized`, though the visible assertions are primarily OpenMP clause diagnostics.

Integration role: Acts as a semantic acceptance/rejection matrix for `private`, covering missing parentheses, empty clauses, non-variables, incomplete types, const-qualified objects, arrays, static shared members, inaccessible constructors, threadprivate variables, and interactions with `shared`, `firstprivate`, `reduction`, and `allocate`.

Risks: Diagnostic text is intentionally exact, so wording churn in Sema can fail the test. Some cases rely on nuanced C++ rules: `const S2` is rejected differently from `const S3`, arrays of const objects diagnose separately, and constructor accessibility is checked through implicit privatization initialization. Positive cases like `private(ba)`, `private(j)`, and nested use inside `omp distribute` are easy to overlook because they are validated by absence of diagnostics.

Study notes: The key distinction is mutability and constructibility. `S2` shows why a const object with mutable fields can be treated differently from plain const objects, while `S4`/`S5` show that privatization may require an accessible default constructor. The `firstprivate(i), private(i)` case is the main data-sharing-conflict example.
