# Research: sources/llvm-project/clang/test/Parser/recursion-limits.cpp

Source group: `group-006021-96852bca899e`
Grouped report: `Docs/researches/groups/group-006021-96852bca899e_research.md`

## `sources/llvm-project/clang/test/Parser/recursion-limits.cpp`
- Purpose: no-diagnostic test for many nested class declarations, ensuring ordinary deep class member lists do not hit recursion limits.
- Key details: `outer` contains 256 inner class declarations.
- Integration/risk/study notes: complements overflow tests by pinning a depth that should remain supported.
