# Research: sources/llvm-project/clang/test/ClangScanDeps/build-session-validation-relocated-modules.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/build-session-validation-relocated-modules.c`
Regression for incremental builds where a newer framework appears earlier on the search path. The split framework tree and `DEPS1/DEPS2` checks verify that a rebuilt module (`MovedDep`) switches to the preferred framework location after invalidation instead of staying bound to an old cached path.
