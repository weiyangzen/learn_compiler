# Research: sources/llvm-project/clang/test/OpenMP/allocate_ast_print.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/allocate_ast_print.cpp`
Purpose: AST-print coverage for plain `#pragma omp allocate` without allocator modifiers. Important symbols are `St1::b`, globals `a/b`, aggregate `d`, template `ST<T>::m`, `foo<T>()`, namespace `ns::a`, and a static local in `main`; checks ensure canonical printed spellings and template instantiation output. Dependencies are AST printer, OpenMP parser/Sema, and PCH replay under both full OpenMP and OpenMP-SIMD modes. Risk/study note: duplicate `#pragma omp allocate(a)` lines intentionally verify repeat printing behavior.
