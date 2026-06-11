# Research: sources/llvm-project/clang/test/SemaCXX/type-definition-in-specifier.cpp

Source group: `group-006077-94f2e26d315d`
Grouped report: `Docs/researches/groups/group-006077-94f2e26d315d_research.md`

## `sources/llvm-project/clang/test/SemaCXX/type-definition-in-specifier.cpp`
Purpose: rejects defining structs/enums directly inside forbidden type-specifier positions. Important symbols: `f0` examples, parameter-type definitions (`pr19018*`), member-function parameter cases, and EH/type interaction in `func_with_eh_and_type`. Dependencies/integration: parser/Sema around declaration contexts; verifies permitted local definitions (`struct S3 {}` as an object declaration) versus forbidden definitions in casts, return types, parameter types, and exception specifications. Risks/study notes: useful reference for where C++ allows tag definitions inline and where it forbids them.
