# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/headerwithdirnamefollowedbyinclude.json

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/headerwithdirnamefollowedbyinclude.json`
Variant CDB for the same directory-name/header-name ambiguity, but without `-IDIR/foodir`. It pairs with a TU that first includes `<foodir>` then `"foodir/foodirheader.h"` to ensure subsequent path resolution is not poisoned.
