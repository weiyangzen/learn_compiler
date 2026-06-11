# Research: sources/llvm-project/clang/test/SemaCXX/typeid-incomplete-local-crash.cpp

Source group: `group-006079-b9aa16f958c5`
Grouped report: `Docs/researches/groups/group-006079-b9aa16f958c5_research.md`

## `sources/llvm-project/clang/test/SemaCXX/typeid-incomplete-local-crash.cpp`
Regression test for `typeid` on incomplete local types in templated/local contexts, aimed at preventing crashes during instantiation and recovery. `gh176397` uses a recursive generic lambda with a local forward-declared `struct S` and `typeid(*static_cast<S *>(nullptr))`; `gh63242` uses a local class declaration shadowing an enum member type, then applies `typeid` to that incomplete local class. Dependencies are just Sema’s `typeid` completeness checks and instantiation-note plumbing. Integration role is robust error reporting for incomplete local types under template/generic-lambda instantiation. Main risk is crashy recovery paths when local forward declarations and dependent contexts interact.
