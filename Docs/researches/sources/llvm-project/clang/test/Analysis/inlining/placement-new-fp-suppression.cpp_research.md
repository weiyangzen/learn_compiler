# Research: sources/llvm-project/clang/test/Analysis/inlining/placement-new-fp-suppression.cpp

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inlining/placement-new-fp-suppression.cpp`
Purpose: regression for false-positive suppression around placement-new allocator chains modeled after Clang/LLVM AST allocation. Important symbols are `alignAddr`, `alignmentAdjustment`, `safe_malloc`, `MallocAllocator`, `BumpPtrAllocator`, `ASTContext::Allocate`, overloaded placement `operator new/new[]`, and test functions `f`/`g`. Dependencies include `system-header-simulator-cxx.h`, `core.CallAndMessage`, and optional `SUPPRESSED`. Study note: the issue is whether a non-null-guaranteeing allocator stack feeding placement new should still produce null-call diagnostics; this file locks that policy down.
