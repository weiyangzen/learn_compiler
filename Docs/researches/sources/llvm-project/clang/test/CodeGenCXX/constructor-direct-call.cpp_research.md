# Research: sources/llvm-project/clang/test/CodeGenCXX/constructor-direct-call.cpp

Source group: `group-005783-a6722e084f10`
Grouped report: `Docs/researches/groups/group-005783-a6722e084f10_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/constructor-direct-call.cpp`
MS extension regression for explicit qualified constructor calls on already allocated objects, contrasting direct ctor calls with copy-ctor-like `memcpy` cases on 32/64-bit Windows ABIs. Key classes are `Test1`, `Test2`, `Test3`, and functions `f1`..`f3`; the risk is mishandling this nonstandard syntax or producing the wrong calling convention.
