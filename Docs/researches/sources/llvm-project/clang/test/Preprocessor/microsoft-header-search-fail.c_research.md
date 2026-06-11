# Research: sources/llvm-project/clang/test/Preprocessor/microsoft-header-search-fail.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/microsoft-header-search-fail.c`
Purpose: split-file test for Microsoft header search rules when they find a sibling header non-portably or fail. Important configuration is `-fms-compatibility` and generated files `test.c`, `include/x/header.h`, `include/y/header.h`, `include/x/culprit.h`, `include/z/header.h`. Integration role: checks a warning when `"y/header.h"` resolves `"culprit.h"` through non-portable parent-chain MS rules, and an error when `"z/header.h"` cannot. Study note: this is a path-resolution policy test, not macro behavior.
