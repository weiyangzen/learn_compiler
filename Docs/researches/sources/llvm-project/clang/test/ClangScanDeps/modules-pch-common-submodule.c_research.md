# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-submodule.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-pch-common-submodule.c`
Checks that when a PCH depends on a precompiled submodule, the scan records the dependency on the top-level module (`ModCommon`) rather than a submodule lacking full metadata like modulemap path. The test copies an input fixture tree, scans/builds PCH then TU, and is mainly about dependency identity normalization across PCH/module boundaries.
