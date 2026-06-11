# Research: sources/llvm-project/clang/lib/Testing/CMakeLists.txt

Source group: `group-005006-8ec6955c74f9`
Grouped report: `Docs/researches/groups/group-005006-8ec6955c74f9_research.md`

## `sources/llvm-project/clang/lib/Testing/CMakeLists.txt`
Purpose: builds internal-only `clangTesting` support library for unit tests. Important configuration: `EXCLUDE_FROM_ALL ON`, `BUILDTREE_ONLY`, sources `CommandLineArgs.cpp` and `TestAST.cpp`, LLVM link components `MC`, `Support`, `TargetParser`, plus private links to `clangAST`, `clangFrontend`, `clangLex`, `clangSerialization`, and `llvm_gtest`. Integration role: test infrastructure, not public Clang library API. Study notes: comments explicitly require consumers to use `target_link_libraries()` directly instead of `clang_target_link_libraries()`.
