# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-throw.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-throw.cpp`
Exception-throw regression ensuring `__cxa_throw` receives a signed destructor pointer and that a user-defined `__cxa_throw` can call it with the matching `ptrauth` operand. This is a tight EH ABI correctness test.
