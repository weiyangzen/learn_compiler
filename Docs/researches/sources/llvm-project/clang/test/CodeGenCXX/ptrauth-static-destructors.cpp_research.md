# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-static-destructors.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-static-destructors.cpp`
Checks signed destructor callbacks in static-destruction registration, both `__cxa_atexit` and `atexit` wrapper paths, with and without function-pointer type discrimination. Integration role is EH/runtime ABI interop for authenticated function pointers.
