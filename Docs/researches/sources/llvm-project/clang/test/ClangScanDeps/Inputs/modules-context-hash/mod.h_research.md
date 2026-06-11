# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-context-hash/mod.h

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/modules-context-hash/mod.h`
Common module header that includes `"dep.h"`. Because different `-I` roots provide different `dep.h` instances, this file is the pivot for hash divergence tests.
