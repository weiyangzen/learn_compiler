# Research: sources/llvm-project/clang/test/CodeGenCXX/member-init-assignment.cpp

Source group: `group-005789-0af2d96b0107`
Grouped report: `Docs/researches/groups/group-005789-0af2d96b0107_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/member-init-assignment.cpp`
A small regression test (`PR7291`) showing that a mem-initializer expression `file_id(arg = 42)` mutates the parameter and initializes the field from the assigned value. The IR checks both stores of `42`; study note: it locks down evaluation order and value propagation inside constructor mem-initializers.
