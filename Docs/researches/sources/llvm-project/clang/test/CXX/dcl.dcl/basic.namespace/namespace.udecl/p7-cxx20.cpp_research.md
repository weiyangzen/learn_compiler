# Research: sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p7-cxx20.cpp

Source group: `group-005091-a23cde9996d7`
Grouped report: `Docs/researches/groups/group-005091-a23cde9996d7_research.md`

## `sources/llvm-project/clang/test/CXX/dcl.dcl/basic.namespace/namespace.udecl/p7-cxx20.cpp`
Purpose: comprehensive test for C++20 `using scoped_enum::enumerator` support in namespace and class scope, with pre-C++20 extension diagnostics. Symbols/config: namespaces `Zero` through `Nine` cover scoped/unscoped enums, class members, dependent bases, access control, repeated using-declarations, and undefined enum members. Integration/risk/study: this is the main regression file for P1099-style enumerator using; risk is mixing ordinary class-member using rules with new enumerator-specific ones.
