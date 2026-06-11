# Research: sources/llvm-project/clang/test/OpenMP/parallel_for_simd_ast_print.cpp

Source group: `group-005896-29b371248849`
Grouped report: `Docs/researches/groups/group-005896-29b371248849_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_for_simd_ast_print.cpp`
- Purpose: AST-printer regression test ensuring `parallel for simd` clauses round-trip correctly across OpenMP 4.5, 5.0, and 5.1, including PCH replay.
- Important symbols: `S7`, `S8`, `reduct`, template `S<T>::result`, `S2<LEN>::func`, and `main` cover printing of `private`, `linear`, `aligned`, `allocate`, `if(parallel:/simd:)`, `nontemporal`, `lastprivate(conditional:...)`, and `order(...)`.
- Configuration: `FileCheck` prefixes `CHECK`, `OMP45`, `OMP50`, `OMP51`; dual modes `-fopenmp` and `-fopenmp-simd`; repeated `-emit-pch`/`-include-pch` runs check AST serialization stability.
- Dependencies/integration: tied to AST pretty-printing and OpenMP clause normalization, e.g. printing `linear(...: step(...))`, explicit qualification of members (`this->S1::a`), and version-gated clause syntax.
- Risks: formatting changes in the printer, clause canonicalization, or OpenMP version gating will invalidate checks even if semantics remain correct.
- Study notes: useful for seeing canonical printed forms Clang chooses after sema normalization, especially for inherited members and newer OpenMP clause modifiers.
