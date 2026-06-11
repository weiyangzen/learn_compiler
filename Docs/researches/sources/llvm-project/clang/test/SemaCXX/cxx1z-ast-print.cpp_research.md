# Research: sources/llvm-project/clang/test/SemaCXX/cxx1z-ast-print.cpp

Source group: `group-006068-51d1137cd58a`
Grouped report: `Docs/researches/groups/group-006068-51d1137cd58a_research.md`

## `sources/llvm-project/clang/test/SemaCXX/cxx1z-ast-print.cpp`
Purpose: AST-printer test for C++17 `auto` non-type template parameters in member variable templates and their printed suffix forms. Important symbols are `TypeSuffix::x`, `TypeSuffix::y`, and `k = TypeSuffix().x<0L> + TypeSuffix().y<0L>`. Dependencies are `-ast-print` plus warning text for required-but-missing variable template definitions. Integration role: keeps printer output stable for templated member access using explicit NTTP suffix spellings. Study note: this is printer-focused but also incidentally checks diagnostic notes for undefined variable template instantiations.
