# Research: sources/llvm-project/clang/test/AST/ByteCode/cxx1z.cpp

Source group: `group-005012-7bdeffaf028c`
Grouped report: `Docs/researches/groups/group-005012-7bdeffaf028c_research.md`

## `sources/llvm-project/clang/test/AST/ByteCode/cxx1z.cpp`
Minimal C++17 NTTP/lifetime test for references and pointers to temporaries and subobjects. Key cases are `addr({})`, `&addr({}).n`, subobject pointer to `arr[1]`, and `__func__` decay in a template argument; its role is guarding APValue/lvalue-base rules for C++17 non-type template arguments, with risk centered on temporary materialization and subobject identity.
