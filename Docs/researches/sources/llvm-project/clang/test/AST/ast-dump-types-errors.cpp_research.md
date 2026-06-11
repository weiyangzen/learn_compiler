# Research: sources/llvm-project/clang/test/AST/ast-dump-types-errors.cpp

Source group: `group-005031-4251dbe5ccfd`
Grouped report: `Docs/researches/groups/group-005031-4251dbe5ccfd_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-types-errors.cpp`
Purpose: minimal textual counterpart to the previous JSON error-path test. It only checks that the type aliases through a bad `sizeof(undef())` produce a `DependentSizedArrayType ... contains-errors dependent` node. Integration role: lightweight guard that textual dumping still surfaces error-carrying type state.
