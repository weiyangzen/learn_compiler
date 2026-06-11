# Research: sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_ast_print.cpp

Source group: `group-005999-9edf098ac41d`
Grouped report: `Docs/researches/groups/group-005999-9edf098ac41d_research.md`

## `sources/llvm-project/clang/test/OpenMP/teams_distribute_parallel_for_simd_ast_print.cpp`

Purpose: AST-printer regression test for `#pragma omp teams distribute parallel for simd`, ensuring OpenMP clauses round-trip correctly across OpenMP 4.5, 5.0, and 5.1, including PCH reparse flows.

Important symbols/configuration:
- `// RUN:` matrix is the core of the test:
  - `-ast-print | FileCheck` verifies printed pragma text.
  - `-emit-pch` then `-include-pch ... -ast-print` verifies stability through serialized ASTs.
  - Separate configurations for `-fopenmp` and `-fopenmp-simd`.
  - Version feature switches use `-fopenmp-version=45`, `=50 -DOMP5`, and default/`-DOMP51`.
- `struct S`, template base `S7<T>`, derived `S8`, template function `tmain<T, N>`, and `main` provide many pragma shapes across ordinary, dependent, and inherited member contexts.
- `CHECK`, `OMP45`, `OMP50`, and `OMP51` patterns encode expected printed spellings.

Dependencies:
- Depends on Clang AST printing, FileCheck, and PCH serialization/deserialization for OpenMP directives and clauses.
- Uses version-gated OpenMP features: `if(simd:...)`, `nontemporal(...)`, and `order(reproducible:concurrent)` / `order(concurrent)`.

Integration role:
- Validates canonical printed form for many clauses: `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `allocate`, `collapse`, `simdlen`, `safelen`, `aligned`, and version-specific `if`, `nontemporal`, `order`.
- Verifies how dependent/member expressions print, especially `this->a`, `T::a`, and `S7<S>::a`.
- Confirms the printer normalizes formatting, spacing, and some qualified references while preserving pragma structure.

Risks:
- This test is brittle by design: formatting changes in AST printing, even whitespace around clause lists, will fail `FileCheck`.
- Some expected output reflects normalization rather than source fidelity, such as repeated `private(this->a)` and qualified member rendering; printer refactors can affect many checks at once.
- Version-conditioned checks must stay synchronized with OpenMP feature availability and parser/printer support.

Study notes:
- This file is about printed representation, not diagnostics; `// expected-no-diagnostics` makes that explicit.
- The PCH round-trip cases matter because OpenMP directive state must survive serialization identically enough to print the same canonical form.
- The `OMP45`/`OMP50`/`OMP51` split is the main guide to which clauses are version-gated in Clang’s printer behavior.
