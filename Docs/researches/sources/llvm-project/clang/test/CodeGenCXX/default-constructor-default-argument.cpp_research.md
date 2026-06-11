# Research: sources/llvm-project/clang/test/CodeGenCXX/default-constructor-default-argument.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/default-constructor-default-argument.cpp`
Purpose: checks that a derived class default constructor invokes a base constructor with its default parameter. Important symbols are `A(int x = 2)`, `B : A`, and global `B x`; the check is a single call to `A::A(int)`. Integration role: tiny ctor-synthesis regression.
