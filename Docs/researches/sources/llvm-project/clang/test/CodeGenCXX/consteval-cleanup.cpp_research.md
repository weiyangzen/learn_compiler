# Research: sources/llvm-project/clang/test/CodeGenCXX/consteval-cleanup.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/consteval-cleanup.cpp`
Ensures a runtime temporary in a `for` condition (`A(1)`) is still destroyed even though a `consteval` object (`P()`) is evaluated during the same comma expression. Key types are `P` and `A`, and function `foo`; the risk is consteval lowering bypassing required runtime cleanup paths.
