# Research: sources/llvm-project/clang/test/OpenMP/target_ast_print.cpp

Source group: `group-005918-cf287789f15b`
Grouped report: `Docs/researches/groups/group-005918-cf287789f15b_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_ast_print.cpp`
- Purpose: LIT/FileCheck regression for Clang AST pretty-printing of `#pragma omp target` across OpenMP 4.5, 5.0/5.x, 5.2, 6.0, and extension mode, including PCH round-trips.
- Important symbols/configuration: macro-gated sections `OMP45`, `OMP5`, `OMP51`, `OMP52`, `OMP60`, `OMPX`; repeated `foo()`, templated `tmain<T, C>()`, `class S`, and `main()` exercise clause printing; `OMP99` adds `requires reverse_offload`.
- Coverage focus: normalization of printed clauses (`map(tofrom: ...)`, modifier reordering like `always,from` / `close,from`), versioned clauses (`device`, `defaultmap`, `thread_limit`, `allocate`, `uses_allocators`, iterator maps), `declare target` / `declare target link`, `this` mapping forms, and template specialization printing.
- Dependencies: `clang_cc1 -ast-print`, `FileCheck`, `-fopenmp` / `-fopenmp-simd`, version flags, and serialized AST/PCH support.
- Integration role: protects the parser + AST printer contract for OpenMP target directives, especially canonical spelling after semantic normalization and template instantiation.
- Risks: very formatting-sensitive; tests will fail on harmless printer whitespace/order changes. Macro partitioning also means behavior is only validated in the explicitly enabled version block.
- Study notes: this file is best read as a version-by-version feature ledger for `target` clause evolution and as a map of which constructs Clang canonicalizes versus preserves verbatim.
