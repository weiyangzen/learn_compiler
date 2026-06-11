# Research: sources/llvm-project/clang/test/CodeGenCXX/symbol-partition.cpp

Source group: `group-005795-38818f3b06b9`
Grouped report: `Docs/researches/groups/group-005795-38818f3b06b9_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/symbol-partition.cpp`
Verifies that `-fsymbol-partition=foo` propagates to user globals, vtable/RTTI/typeinfo symbols, the chosen `ifunc`, and function definitions. The important symbols are `gv`, `S::f`, the vtable/typeinfo/type name symbols, and the resolver `f`. This matters to linker partitioning and any tool reading IR-level `partition` attributes.
