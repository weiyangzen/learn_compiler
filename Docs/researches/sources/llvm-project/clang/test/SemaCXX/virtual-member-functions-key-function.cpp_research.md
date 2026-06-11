# Research: sources/llvm-project/clang/test/SemaCXX/virtual-member-functions-key-function.cpp

Source group: `group-006081-00ee8ed6f967`
Grouped report: `Docs/researches/groups/group-006081-00ee8ed6f967_research.md`

## `sources/llvm-project/clang/test/SemaCXX/virtual-member-functions-key-function.cpp`
Purpose: tests destructor/operator-delete interaction for polymorphic classes and ensures nested-class key-function computation is stable when the first virtual has an inline body. Important symbols are `A`, bad derived classes `B`/`C` with only placement delete, and `Outer::Inner`; integration role is virtual destructor semantic checking plus ABI key-function bookkeeping. Risks/study notes: C++11 diagnoses deleted overriding destructors, while pre-C++11 routes through “no suitable operator delete”; nested class portion guards against inconsistent ABI metadata.
