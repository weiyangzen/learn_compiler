# Research: sources/llvm-project/clang/test/ClangScanDeps/vfsoverlay.cpp

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/vfsoverlay.cpp`
Baseline VFS overlay scan test for both clang and clang-cl. The source includes `not_real.h`, which is expected to resolve through `vfsoverlay.yaml` to `Inputs/header.h`; this is a compact fixture for overlay-aware dependency extraction.
