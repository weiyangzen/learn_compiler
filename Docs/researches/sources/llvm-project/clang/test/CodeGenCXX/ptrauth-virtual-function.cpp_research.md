# Research: sources/llvm-project/clang/test/CodeGenCXX/ptrauth-virtual-function.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptrauth-virtual-function.cpp`
Large end-to-end ptrauth virtual-dispatch file covering signed vtable entries, authenticated calls, covariant returns, multiple/virtual inheritance, constructor/destructor vptr stores, and VTT-based construction on Darwin and ELF. It is the broadest virtual-function ptrauth integration test here; any change to slot discriminators, vptr signing/authentication, or construction-vtable handling will surface in this file.
