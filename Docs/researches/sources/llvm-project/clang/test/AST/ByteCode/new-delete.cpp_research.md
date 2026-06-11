# Research: sources/llvm-project/clang/test/AST/ByteCode/new-delete.cpp

Source group: `group-005013-09aa7614c4ef`
Grouped report: `Docs/researches/groups/group-005013-09aa7614c4ef_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/new-delete.cpp`
- Purpose: exhaustive C++20 dynamic-allocation constexpr test suite for `new`, `delete`, arrays, allocator-based allocation, placement/new variants, destructor execution, leak detection, mismatched deallocation, negative/huge array bounds, and virtual delete behavior. Pre-C++20 fallback at the end verifies rejection before the feature is allowed.
- Important symbols include global `Global`, namespaces like `Arrays`, `placement_new_delete`, `memory_leaks`, `DeleteRunsDtors`, `OperatorNewDelete`, `Limits`, `IncompleteArray`, and custom `std::allocator`/`construct_at` shims. Integration role is one of the main semantic stress tests for heap modeling in the bytecode interpreter; high-risk areas are lifetime start vs allocated storage, deallocation provenance matching, virtual/base deletes, and diagnostic quality for leaks and invalid deletes.
