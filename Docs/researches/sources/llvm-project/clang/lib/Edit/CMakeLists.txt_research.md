# Research: sources/llvm-project/clang/lib/Edit/CMakeLists.txt

Source group: `group-004907-f862407214c1`
Grouped report: `Docs/researches/groups/group-004907-f862407214c1_research.md`

## `sources/llvm-project/clang/lib/Edit/CMakeLists.txt`
Builds the `clangEdit` library from `Commit.cpp`, `EditedSource.cpp`, and `RewriteObjCFoundationAPI.cpp`, linking LLVM `Support` plus `clangAST`, `clangBasic`, and `clangLex`. Its integration role is purely build wiring: this is the edit/migration subsystem boundary within Clang. Study note: the dependency set matches the implementation mix of source-location math, lexer-based validation, and AST-driven Objective-C rewrites.
