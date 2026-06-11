# Research: sources/llvm-project/clang/test/SemaCXX/cdtor-fn-try-block.cpp

Source group: `group-006064-e189ba78c6a0`
Grouped report: `Docs/researches/groups/group-006064-e189ba78c6a0_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cdtor-fn-try-block.cpp`
Purpose: diagnostics for referencing members inside constructor/destructor function-try-block handlers. Important symbols: classes `A` through `I`, `FileScope`, static-vs-non-static member accesses. Dependencies/config: C++14 with exceptions enabled. Integration role: warns on implicit use of non-static members in ctor/dtor handlers while permitting static members, types, enums, and nested ordinary `try` blocks. Risks/study notes: the core distinction is function-try-block handler vs ordinary catch block.
