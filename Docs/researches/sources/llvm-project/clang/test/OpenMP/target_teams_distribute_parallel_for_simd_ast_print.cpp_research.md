# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_ast_print.cpp

Source group: `group-005955-d6f6a34018fa`
Grouped report: `Docs/researches/groups/group-005955-d6f6a34018fa_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_parallel_for_simd_ast_print.cpp`
Purpose: AST-printing regression test for the canonical pretty-printed form of `#pragma omp target teams distribute parallel for simd` constructs across OpenMP 5.0 and 5.1, including PCH round-trips.

Important symbols/configuration:
- `// RUN:` matrix covers `-ast-print`, `-emit-pch`/`-include-pch`, `-verify`, both `-fopenmp` and `-fopenmp-simd`, and OpenMP version toggling via `-fopenmp-version=50` or `-DOMP51`.
- `// CHECK:` / `OMP50` / `OMP51` lines verify exact pretty-printed pragma spelling.
- OpenMP allocator handles (`omp_pteam_mem_alloc`, etc.) are declared locally to support `allocate(...)` and `uses_allocators(...)` clauses.
- `struct S`, template base `S7<T>`, derived `S8`, template function `tmain`, and `main` cover member access forms (`a`, `this->a`, `T::a`, `S7<S>::a`), clause normalization, reductions, `aligned`, `simdlen`, `safelen`, `num_teams`, `thread_limit`, and version-specific `order(...)`.

Dependencies:
- Depends on Clang AST pretty-printer stability, `FileCheck`, and PCH serialization preserving OpenMP AST nodes.
- Uses C++ templates/inheritance to ensure printed member references are canonicalized correctly.

Integration role:
- Confirms not only that parsing succeeds (`expected-no-diagnostics`) but that Clang reprints pragmas in a normalized, semantically faithful form.
- Cross-checks versioned syntax differences: OpenMP 5.0 `order(concurrent)` vs 5.1 `order(reproducible: concurrent)`.

Risks:
- Highly sensitive to pretty-printer formatting: whitespace, qualifier spelling, and canonical member paths.
- PCH runs mean serialization changes can fail this test even if direct parsing still works.
- The file mixes many clause kinds, so a printer change in one clause can break several checks.

Study notes:
- The printer canonicalizes some member references to `this->...` forms in checks, even when source used shorter names.
- Multiple near-duplicate constructs exist in templates and non-templates to ensure consistent printing across instantiated and non-instantiated contexts.
- This file is about AST output shape, not diagnostics or runtime correctness.
