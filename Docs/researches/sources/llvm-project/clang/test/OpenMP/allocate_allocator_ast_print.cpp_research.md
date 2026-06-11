# Research: sources/llvm-project/clang/test/OpenMP/allocate_allocator_ast_print.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/allocate_allocator_ast_print.cpp`
Purpose: AST-print test for `#pragma omp allocate` with explicit `allocator(...)`, including globals, statics, namespace members, templates, and PCH replay for both `-fopenmp` and `-fopenmp-simd`. Important symbols are the externally declared allocator handles, `St1::b`, globals `a/b/c`, template `ST<T>::m`, and `foo<T>()`; FileCheck focuses on printed pragma spellings. Dependencies are parser/Sema, AST printer, PCH serialization, and the extension that accepts these directives under `-fopenmp-simd`. Risk/study note: no IR assertions here; it is mainly a syntax/serialization preservation test.
