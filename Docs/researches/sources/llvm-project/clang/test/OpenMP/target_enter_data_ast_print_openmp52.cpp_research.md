# Research: sources/llvm-project/clang/test/OpenMP/target_enter_data_ast_print_openmp52.cpp

Source group: `group-005922-e0c0a023fe42`
Grouped report: `Docs/researches/groups/group-005922-e0c0a023fe42_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_enter_data_ast_print_openmp52.cpp`
- Purpose: focused AST-print test for the OpenMP 5.2 default map-type behavior on `target enter data`.
- Configuration: only `-fopenmp-simd -fopenmp-version=52`, tested directly and via PCH; `FileCheck` uses `CHECK` and `CHECK-52`; no diagnostics expected.
- Important symbols:
  - Template `tmain<T, C>` with `map(i_def)` and `map(to: i)`.
  - `main` repeats the pattern for `a_def/a` and `b_def/b`.
- Key behavior under test:
  - Unqualified `map(var)` on `target enter data` is AST-printed as `map(to: var)` in OpenMP 5.2.
  - Explicit `map(to: ...)` remains unchanged.
- Dependencies/integration: frontend AST pretty-print regression; also checks PCH round-trip stability for the 5.2 canonicalization.
- Risks: narrow but brittle to any future change in default-map pretty-print policy or clause canonicalization rules.
- Study notes: this file is the minimal visible proof that OpenMP 5.2 treats omitted map-type on `target enter data` as `to` during printing/canonicalization.
