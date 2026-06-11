# Research: sources/llvm-project/clang/test/ClangScanDeps/header-search-pruning.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/header-search-pruning.cpp`
Front-end test for `-optimize-args=header-search`. By swapping `INCLUDE_A` / `INCLUDE_B` in the CDB, it checks that the generated module command keeps only needed `-I` entries and preserves their order.
