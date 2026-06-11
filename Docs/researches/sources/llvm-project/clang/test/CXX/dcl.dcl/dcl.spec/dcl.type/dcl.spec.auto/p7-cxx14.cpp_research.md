# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p7-cxx14.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/dcl.spec/dcl.type/dcl.spec.auto/p7-cxx14.cpp`
Purpose: contrasts `auto` vs `decltype(auto)` deduction for variables and return types, including reference preservation, initializer-list rejection, and multi-declarator conflicts. Symbols/config: aliases like `Int`, `IntLRef`, functions `f1a..f5dd`, and variable forms `x3a/x3d/...`. Integration/risk/study: this is the main semantics file for `decltype(auto)`; the key risk is losing/refusing value category in returns.
