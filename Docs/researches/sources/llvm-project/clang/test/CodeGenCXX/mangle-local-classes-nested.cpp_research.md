# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-local-classes-nested.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-local-classes-nested.cpp`
Purpose: tests deeply nested local-class name construction. `L1()` nests local `struct S` inside local `struct S::L2()` twice, `F()` checks nested class members inside local classes, and `H()` forces a local derived class with a vtable. Integration role: validates full qualification chains for nested local scopes and repeated short names. Risk: repeated `S`/`L2`/`L3*` identifiers make numbering bugs easy to miss without explicit checks.
