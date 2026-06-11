# Research: sources/llvm-project/clang/test/OpenMP/parallel_ast_print.cpp

Source group: `group-005893-af1cf7b2df09`
Grouped report: `Docs/researches/groups/group-005893-af1cf7b2df09_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_ast_print.cpp`
- Purpose: AST printer and AST dump regression test for `#pragma omp parallel` syntax, especially normalization of clause spelling across templates, inheritance, reductions, OpenMP 5.1/6.0 additions, and threadprivate declarations.
- Important configuration: `RUN` lines cover `-ast-print`, PCH reuse, `-fopenmp` and `-fopenmp-simd`, plus version gates for OpenMP 5.1 (`OMP51`) and 6.0 (`OMP60`). One run uses `-ast-dump` for new 6.0 default-clause forms.
- Important symbols: `S1`, `S7<T>`, `S8`, template `S<T>` with `#pragma omp threadprivate(TS)`, global `thrp`, template `tmain`, `mainVC` under `OMP60`, and `main`.
- Dependencies: Clang AST printer/dumper, OpenMP clause parsing, template instantiation, and versioned directive features like `proc_bind(primary)`, `num_threads(strict: ...)`, `message("msg")`, `severity(...)`, `default(firstprivate: aggregate)`, and `default(private: scalar)`.
- Integration role: Ensures source-to-source style output preserves semantically normalized OpenMP clauses, qualified member references (`this->a`, `this->S7<S1>::a`), array section reductions, and new standard spellings.
- Risks: Printer formatting changes can invalidate many `CHECK` lines. The file mixes semantic coverage with pretty-print style expectations, so harmless formatting refactors may require mass updates.
- Study notes: This is primarily about canonical printed form, not runtime behavior. The interesting cases are how dependent names and base-class members are rewritten, and how OpenMP 6.0 default-clause categories appear in both AST dump and printed source.
