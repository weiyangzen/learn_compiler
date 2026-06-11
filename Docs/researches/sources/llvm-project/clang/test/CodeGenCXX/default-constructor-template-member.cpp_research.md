# Research: sources/llvm-project/clang/test/CodeGenCXX/default-constructor-template-member.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default-constructor-template-member.cpp`
Purpose: checks synthesized default constructor of a class with a templated member object. Important symbols are `A<T>`, `B { A<int> x; }`, and `a()`; checks ensure `B::B()` is emitted and calls `A<int>::A()`. Integration role: template-member construction smoke test.
