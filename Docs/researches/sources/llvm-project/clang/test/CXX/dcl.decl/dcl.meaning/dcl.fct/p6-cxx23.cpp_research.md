# Research: sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p6-cxx23.cpp

Source group: `group-005092-83e5d8519f24`
Grouped report: `Docs/researches/groups/group-005092-83e5d8519f24_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.decl/dcl.meaning/dcl.fct/p6-cxx23.cpp`
Purpose: C++23 test for explicit object parameter restrictions in requires expressions and template parameter lists. `requires (this int)` is rejected, and `template<this auto>` is not a valid template parameter form. Integration is early support validation around explicit object parameter syntax.
