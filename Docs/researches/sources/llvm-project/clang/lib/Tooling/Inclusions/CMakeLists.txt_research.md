# Research: sources/llvm-project/clang/lib/Tooling/Inclusions/CMakeLists.txt

Source group: `group-005007-e7a133de192e`
Grouped report: `Docs/researches/groups/group-005007-e7a133de192e_research.md`

## `sources/llvm-project/clang/lib/Tooling/Inclusions/CMakeLists.txt`
Build config for `clangToolingInclusions`. It creates the `clangToolingInclusions` library from `HeaderAnalysis.cpp`, `HeaderIncludes.cpp`, and `IncludeStyle.cpp`, links `clangBasic`, `clangLex`, and `clangToolingCore`, declares `LLVM_LINK_COMPONENTS support`, and adds the `Stdlib` subdirectory. Integration-wise this is the boundary between generic include-manipulation code and the separate standard-library mapping component. Study note: the library split implies stdlib symbol/header knowledge is optional and layered underneath `Inclusions/Stdlib`.
