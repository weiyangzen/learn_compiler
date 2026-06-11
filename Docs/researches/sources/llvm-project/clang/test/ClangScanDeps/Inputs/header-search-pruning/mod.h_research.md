# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/mod.h

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/mod.h`
Conditional-include fixture used by path-pruning tests. It always includes `begin.h`/`end.h` and conditionally includes `a.h`/`b.h` under `INCLUDE_A` / `INCLUDE_B`, so module command-line pruning should keep only the actually relevant `-I` paths.
