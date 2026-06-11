# Research: sources/llvm-project/clang/test/CodeGenCXX/initializer-list-ctor-order.cpp

Source group: `group-005787-17c2a56c9baa`
Grouped report: `Docs/researches/groups/group-005787-17c2a56c9baa_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/initializer-list-ctor-order.cpp`
- Purpose: ensures initializer-list elements are evaluated in source order when constructing objects and base subobjects.
- Important symbols/config: `A(int,int)`, calls `A a{f(), g()};` and `B::B() : A{f(), g()} {}`.
- Dependencies/integration: Itanium and MSABI targets; `CHECK` simply enforces `f()` call before `g()`.
- Risks/study notes: concise semantic-order test with ABI-independent intent.
