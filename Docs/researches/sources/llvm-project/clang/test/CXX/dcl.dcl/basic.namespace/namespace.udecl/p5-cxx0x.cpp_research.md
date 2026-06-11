# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p5-cxx0x.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p5-cxx0x.cpp`
Purpose: confirms using-declarations cannot name a template specialization directly. Symbols/config: `B : A` attempts `using A::f<double>;` and `using A::X<int>;`, both rejected. Integration/risk/study: straightforward parser/Sema rule for the C++11 using-declaration grammar.
