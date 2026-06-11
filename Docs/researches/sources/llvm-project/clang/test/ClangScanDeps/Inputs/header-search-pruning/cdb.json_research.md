# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/cdb.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/header-search-pruning/cdb.json`
Compilation database template for `header-search-pruning.cpp`. Important flags are many `-I` entries, `-fmodules`, `-fcxx-modules`, implicit module building, a fixed cache path, and `-fmodule-map-file`; the test replaces `DIR` and `DEFINES` to compare pruned search-path results.
