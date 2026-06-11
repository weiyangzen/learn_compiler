# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_ast_print.cpp

Source group: `group-005943-e7e3cfb61947`
Grouped report: `Docs/researches/groups/group-005943-e7e3cfb61947_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_ast_print.cpp`
- Purpose: AST printer regression test for `#pragma omp target teams distribute`, ensuring normalized pretty-print output after parsing and PCH replay.
- Important configuration: runs with `-ast-print` and `-Wno-openmp-mapping` for both `-fopenmp` and `-fopenmp-simd`; expected no diagnostics.
- Important symbols: allocator handle declarations plus standard allocator globals support `allocate(...)` and `uses_allocators(...)`; `S`, template base `S7<T>`, derived `S8`, templated `tmain`, and `main` exercise clause printing in templates, inheritance, member access, and ordinary loops.
- Print expectations: checks canonical rendering of `private`, `firstprivate`, `shared`, `reduction`, `collapse`, `num_teams`, `thread_limit`, `allocate`, `uses_allocators`, and member expressions like `private(this->a)` / `private(this->S::a)`; also verifies loop bodies and spacing normalization.
- Dependencies/integration: tied to Clang AST printing and pragma clause canonicalization rather than codegen; PCH runs ensure the printed form survives serialization/deserialization.
- Risks: fragile to formatting policy changes, whitespace tweaks, and how dependent member references are canonicalized in the printer.
- Study notes: strong source for how Clang chooses to pretty-print OpenMP clauses, especially rewriting shorthand member references into explicit `this->...` forms.
