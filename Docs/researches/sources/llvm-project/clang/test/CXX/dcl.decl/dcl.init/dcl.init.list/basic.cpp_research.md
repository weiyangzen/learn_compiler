# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/basic.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/basic.cpp`
Purpose: simple list-initialization regression cases. It verifies that a reference cannot bind directly to an initializer list and that template instantiation still diagnoses narrowing from `int` to `float`. Integration is basic narrowing diagnostics plus template instantiation notes.
