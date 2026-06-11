# Research: sources/llvm-project/clang/test/CodeGenCXX/member-init-anon-union.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-init-anon-union.cpp`
Exercises constructor emission for anonymous unions with active-member initializers at global and local scope, plus union `B` containing an anonymous struct with a non-trivial member `A x` and default member initializer `y = 123`. The checks make sure synthesized constructors call `make_a`, invoke `A::A()`, and only initialize the selected union member path; main risk is incorrect active-member choice or double-initialization in union constructors.
