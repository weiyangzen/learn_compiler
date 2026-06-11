# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-extern-submodule.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-extern-submodule.c`
Tests dependency discovery with `extern module` submodules and Objective-C `@import`. Module `first` includes `second/sub.h`, which imports `third`; scan output must include the right modulemap file deps and only necessary explicit module args without redundantly naming transitive submodule maps.
