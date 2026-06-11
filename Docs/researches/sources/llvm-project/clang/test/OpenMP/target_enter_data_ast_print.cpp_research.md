# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_ast_print.cpp

Source group: `group-005922-e0c0a023fe42`
Grouped report: `Docs/researches/groups/group-005922-e0c0a023fe42_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_ast_print.cpp`
- Purpose: AST-print normalization test for `#pragma omp target enter data` across many clause combinations and under both plain OpenMP and `-fopenmp-simd`.
- Configuration:
  - Multiple `RUN:` lines cover OpenMP 4.5, 5.2, and default-version parsing.
  - Each mode is tested directly and through PCH include/reparse.
  - Output is checked with `FileCheck`; `// expected-no-diagnostics`.
- Important symbols/configuration:
  - Template `tmain<T, C>` and concrete `main`.
  - Clause combinations exercised: `map(to: ...)`, `map(alloc: ...)`, `map(always,alloc: ...)`, `if(target enter data: ...)`, plain `if(...)`, `nowait`, and `depend(in: ...)` with array sections.
  - Uses both scalar variables and array section syntax like `x[0:10]`, `argv[i:argc]`, `x[:]`.
- Integration role:
  - Verifies AST pretty-print preserves or canonicalizes directive spelling and clause ordering consistently.
  - Confirms template instantiations print specialized forms the same way as generic templates.
  - PCH runs ensure pragma AST survives serialization/deserialization.
- Notable normalization behavior:
  - Pretty-printer removes some whitespace and prints canonical clause text such as `if(target enter data: ...)`.
  - Clause ordering in output is fixed by AST/printer behavior, not necessarily source order.
- Risks: printer-format tests are sensitive to cosmetic formatting changes, clause reordering, or map-clause canonicalization.
- Study notes: useful for understanding the frontend’s canonical textual form for `target enter data`, especially how `depend` and `if(target enter data: ...)` are rendered.
