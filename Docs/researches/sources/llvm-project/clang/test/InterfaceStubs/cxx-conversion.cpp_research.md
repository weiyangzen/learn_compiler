# Research: sources/llvm-project/clang/test/InterfaceStubs/cxx-conversion.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/cxx-conversion.cpp`
Purpose: covers conversion-operator declarations in templates during stub emission. Important symbol: `operator long() const` inside `C1<T>`. Integration: type-only construct should not emit symbols. Risk/study: parser/AST walker regression test.
