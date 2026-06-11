# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-init-reference.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-init-reference.cpp`
Minimal test that a reference member initializer stores the address of the bound global `x` during global construction of `z`. Important symbols are `A::A()` and `z`; the failure mode is straightforward misbinding of a reference member.
