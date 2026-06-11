# Research: sources/llvm-project/clang/test/PCH/chain-openmp-allocate.cpp

Source group: `group-006018-3f292ff1ab60`
Grouped report: `Docs/researches/groups/group-006018-3f292ff1ab60_research.md`

## `sources/llvm-project/clang/test/PCH/chain-openmp-allocate.cpp`
Purpose: chained-PCH test that an OpenMP `allocate` directive attached to global `a` survives AST printing and codegen. Important symbols are allocator handle declarations, global `int a`, and `#pragma omp allocate(a) allocator(omp_default_mem_alloc)`. Dependencies/integration: OpenMP directive state in global declarations, with/without TLS use. Risk/study note: directive attaches to a declaration defined in an earlier AST layer, so update records must preserve the association.
