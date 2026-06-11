# Research: sources/llvm-project/clang/test/ClangScanDeps/headerwithdirnamefollowedbyinclude.cpp

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/headerwithdirnamefollowedbyinclude.cpp`
Follow-up to the prior test, adding `"foodir/foodirheader.h"` after `<foodir>`. It ensures the first include does not corrupt later quoted-include resolution or reported dependencies.
