# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.array/p1-cxx0x.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.array/p1-cxx0x.cpp`
Purpose: checks that fixed-bound arrays with `auto` element type cannot be initialized from an array expression. Both `auto a[5] = b;` and `auto *c[5] = b;` are rejected as incompatible initializers. Integration is a small placeholder-type/array declarator test.
