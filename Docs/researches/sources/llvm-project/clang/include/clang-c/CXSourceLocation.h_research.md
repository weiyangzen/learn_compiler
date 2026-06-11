# Research: sources/llvm-project/clang/include/clang-c/CXSourceLocation.h

Source group: `group-004760-7a0e00415517`
Grouped report: `Docs/researches/groups/group-004760-7a0e00415517_research.md`

## `sources/llvm-project/clang/include/clang-c/CXSourceLocation.h`
Defines POD ABI structs `CXSourceLocation`, `CXSourceRange`, and `CXSourceRangeList`, plus APIs for equality/order tests, macro-expansion vs spelling/presumed/file locations, and range decomposition. This is central to all libclang tooling that maps AST entities back to files/lines/columns. Risk/study note: several APIs differ specifically in macro-handling semantics, which is an important behavioral distinction for consumers.
