# Research: sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_ast_print.cpp

Source group: `group-005964-899cb87091d6`
Grouped report: `Docs/researches/groups/group-005964-899cb87091d6_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_teams_distribute_simd_ast_print.cpp`
- Purpose: AST-print regression test ensuring Clang reproduces `target teams distribute simd` pragmas in canonical printed form, including newer OpenMP 5.0/5.1 clauses and PCH round-tripping.
- Important configuration: a large `// RUN:` matrix checks AST printing for OpenMP 4.5, 5.0, and 5.1, with and without PCH (`-emit-pch` / `-include-pch`), and under both `-fopenmp` and `-fopenmp-simd`. `FileCheck` prefixes `CHECK`, `OMP45`, `OMP50`, `OMP51` encode expected printed pragma forms.
- Important symbols: allocator-handle declarations for `allocate`/`uses_allocators`; `struct S`; template base class `S7<T>` and derived `S8`; template function `tmain`; `main`. The methods deliberately use many clauses: `private`, `firstprivate`, `shared`, `reduction`, `num_teams`, `thread_limit`, `simdlen`, `safelen`, `aligned`, `linear`, `if(simd:)`, `nontemporal`, `order(...)`, `allocate`, `uses_allocators`.
- Dependencies/integration: tightly coupled to Clang AST printer/canonicalizer behavior. It also checks how member expressions print in dependent and inherited contexts (`a`, `this->a`, `T::a`, `S7<S>::a`) and how clause spellings change across OpenMP versions (`order(concurrent)` vs `order(unconstrained: concurrent)`).
- Risks covered: loss of clause ordering, wrong qualification of member references in printed pragmas, version-gated clause spelling drift, failure to preserve whitespace/canonical formatting expected by `FileCheck`, and PCH serialization/deserialization mismatches.
- Study notes: unlike the other files, this one expects no diagnostics; failures here indicate frontend representation/printing regressions rather than semantic rejection bugs. The `CHECK` comments document Clang’s normalized pragma output and are a good reference for how parsed clauses are re-emitted after semantic analysis.
