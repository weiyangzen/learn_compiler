# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/p7-cxx11-nowarn.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.init/dcl.init.list/p7-cxx11-nowarn.cpp`
Purpose: mirrors `p7-0x.cpp` but verifies behavior when narrowing is downgraded from error to warning via `-Wno-error`. It exercises the same categories with `expected-warning` instead of `expected-error`. Integration role is warning-group plumbing and compatibility mode, not changed language rules.
