# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p6-cxx11.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p6-cxx11.cpp`
Purpose: diagnostic-quality test that `using A::B;` on a namespace suggests `using namespace`. Symbols/config: `CHECK` line validates parseable fix-it insertion before `using`. Integration/risk/study: this is a user-facing diagnostic test more than a semantics test.
