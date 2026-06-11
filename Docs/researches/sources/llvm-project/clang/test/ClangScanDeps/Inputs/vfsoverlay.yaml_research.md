# Research: sources/llvm-project/clang/test/ClangScanDeps/Inputs/vfsoverlay.yaml

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/Inputs/vfsoverlay.yaml`
VFS overlay mapping virtual `not_real.h` to `Inputs/header.h`. This is the source of truth for tests that ensure scan-deps respects overlays while still tracking real file dependencies correctly.
