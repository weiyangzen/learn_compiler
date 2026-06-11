# Research: sources/llvm-project/clang/test/OpenMP/align_clause_ast_print.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/align_clause_ast_print.cpp`
Purpose: validates AST dump/print fidelity for `#pragma omp allocate(... ) align(...)` in C++14, including PCH replay. Important symbols are `foo1`, `foo2`, the `omp_allocator_handle_t` enum, and template `run<T,size>()`; `DUMP` checks look for `OMPAllocateDeclAttr`, `OMPAlignClause`, `OMPAllocatorClause`, and template substitution nodes, while `PRINT` checks canonical pragma spelling. Dependencies are AST printer/dumper, OpenMP parser/Sema, and PCH serialization. Risk/study note: it verifies syntax preservation and semantic attachment, not runtime lowering.
