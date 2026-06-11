# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-thunks.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-thunks.cpp`
Small regression for virtual thunks under ptrauth: the thunked deleting destructor for `Test1::D` must authenticate the signed vtable before use. Study here if changing thunk prologues or virtual-base adjustment code.
