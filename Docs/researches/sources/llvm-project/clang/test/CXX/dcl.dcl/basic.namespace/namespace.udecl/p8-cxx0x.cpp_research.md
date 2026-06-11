# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p8-cxx0x.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p8-cxx0x.cpp`
Purpose: rejects namespace-scope using-declarations that refer to class members, while validating diagnostic fix-its that suggest alias/reference alternatives. Symbols/config: many `using X::...` / `using S::...` cases, dependent examples in `PR21933`, partial substitution cases, and `RepeatedMember` ambiguity. Integration/risk/study: notable for diagnostic UX and dependent-context handling; study the distinction between importing a class member into namespace scope vs aliasing a type/value.
