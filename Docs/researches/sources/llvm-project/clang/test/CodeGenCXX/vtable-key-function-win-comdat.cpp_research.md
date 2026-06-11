# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-key-function-win-comdat.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-key-function-win-comdat.cpp`
Purpose: ensure weakly-emitted vtable/typeinfo/name symbols on MinGW share stable COMDAT groups without duplicate suffixed groups. Important symbols are `Test1a`, its inline key-function setup, and checks for `$_ZTV6Test1a`, `$_ZTI6Test1a`, and `$_ZTS6Test1a` comdats plus their IR definitions. Dependencies are Windows GNU COMDAT emission and Itanium mangling on Windows. Risk/study note: duplicate COMDAT naming would be a linker-facing ABI regression.
