# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-via-submodule.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-via-submodule.c`
Similar PCH regression, but here the common prebuilt dependency is discovered through a submodule import path instead of top-level inclusion. The expected behavior is still stable top-level dependency tracking (`ModCommon` for PCH, `ModTU` for TU), so this file is useful for studying discovery through submodule export graphs.
