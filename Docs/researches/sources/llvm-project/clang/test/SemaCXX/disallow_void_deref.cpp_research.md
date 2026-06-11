# Research: sources/llvm-project/clang/test/SemaCXX/disallow_void_deref.cpp

Source group: `group-006071-97f307cbe60b`
Grouped report: `Docs/researches/groups/group-006071-97f307cbe60b_research.md`

## `sources/llvm-project/clang/test/SemaCXX/disallow_void_deref.cpp`
Purpose: checks that dereferencing `void*` is rejected both normally and inside C++20 requires-expressions/concepts. Symbols are `f(void*)`, concept `deref`, and `static_assert(deref<void*>)`. Integration role: ensures the invalid operation is surfaced through concept diagnostics with the failed requirement note; risk is poor constraint-diagnostic plumbing.
