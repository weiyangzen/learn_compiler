# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-current-modulemap-file-dep.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-current-modulemap-file-dep.c`
VFS overlay test ensuring module command lines may reference virtual modulemap paths, but JSON `file-deps` should still record the real on-disk module map. The split overlay plus `header-impl.c` isolates that distinction cleanly.
