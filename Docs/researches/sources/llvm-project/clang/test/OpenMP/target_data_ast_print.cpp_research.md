# Research: sources/llvm-project/clang/test/OpenMP/target_data_ast_print.cpp

Source group: `group-005919-19638bf3c3c5`
Grouped report: `Docs/researches/groups/group-005919-19638bf3c3c5_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_data_ast_print.cpp`
- Purpose: AST-print canonicalization test for `#pragma omp target data`, across OpenMP 5.0/5.1/6.0 and extension mode.
- Important symbols/config:
  - Template `tmain<T,C>` and `main` exercise many clauses:
    - implicit `map(c)` normalization to `map(tofrom: c)`,
    - `if(target data: ...)` printing,
    - array sections,
    - `always`, `close`, `present`, `self`, `ompx_hold`,
    - nested `target data` containing nested `target`.
  - Preprocessor gates:
    - `OMP51` enables `present`,
    - `OMP60` enables `self`,
    - `OMPX` enables `ompx_hold`.
- Dependencies: Clang AST pretty-printer, OpenMP clause normalization, PCH round-trip.
- Integration role: source-to-AST-print stability test; catches parser/AST/pretty-printer mismatches rather than runtime lowering issues.
- Risks: highly formatting-sensitive; whitespace or canonical spelling changes can break checks.
- Study notes: useful for understanding the printer’s normalized surface syntax, especially default `tofrom` mapping.
