# Research: sources/llvm-project/clang/test/VFS/relative-path.c

Source group: `group-006096-c10e9f7e65af`
Grouped report: `Docs/researches/groups/group-006096-c10e9f7e65af_research.md`

## `sources/llvm-project/clang/test/VFS/relative-path.c`
Purpose: positive regression for relative-path overlays and root-relative overlays. It first uses the general `vfsoverlay.yaml`, then two variants of `root-relative-overlay.yaml`, always including `not_real.h` and calling `bar()`. Integration role is path resolution for relative overlay files and relative `external-contents`.
