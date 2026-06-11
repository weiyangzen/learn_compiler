# Research: sources/llvm-project/clang/test/InterfaceStubs/indirect-field-decl.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/indirect-field-decl.cpp`
Purpose: AST coverage for anonymous union field declarations inside templates. Important symbol: template `C2` with anonymous union member `c`. Integration: should emit no API surface. Risk/study: pure traversal regression guard.
