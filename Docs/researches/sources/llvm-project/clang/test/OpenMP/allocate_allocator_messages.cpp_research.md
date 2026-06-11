# Research: sources/llvm-project/clang/test/OpenMP/allocate_allocator_messages.cpp

Source group: `group-005842-0913062d15e2`
Grouped report: `Docs/researches/groups/group-005842-0913062d15e2_research.md`

## `sources/llvm-project/clang/test/OpenMP/allocate_allocator_messages.cpp`
Purpose: negative diagnostics for the `allocator(...)` clause on `#pragma omp allocate`. Important cases cover bad tokens, missing parentheses, missing `omp_allocator_handle_t`, wrong argument types, allocator mismatches across repeated directives, and restrictions on allowed allocators for static-storage variables. Dependencies are OpenMP parser/Sema, type lookup for `omp_allocator_handle_t`, and previous-directive state tracking. Risk/study note: this file specifically checks consistency diagnostics across multiple declarations, not just single-directive validity.
