# Research: sources/llvm-project/clang/test/SemaCXX/cxx1y-sized-deallocation.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1y-sized-deallocation.cpp`
Purpose: checks sized deallocation support and placement-new/delete matching in C++14. Important symbols: declarations of `operator delete(void*, size_t)` / `delete[]`, direct calls in `f`, and placement `new (123) S` with mismatched delete. Dependencies are operator new/delete lookup, noexcept properties, and placement deallocation rules. Integration role: ABI-sensitive test because sized delete affects emitted call targets and overload resolution. Study note: the failing `new (123) S` case ensures Clang rejects treating a non-placement delete as a cleanup partner for a placement allocation.
