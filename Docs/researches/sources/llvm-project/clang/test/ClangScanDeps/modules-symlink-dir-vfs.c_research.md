# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-vfs.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-vfs.c`
Checks that framework directories participating in VFS remapping are not over-canonicalized away from the overlay root. The overlay remaps headers under `frameworks-symlink/FW.framework/Headers` to copied files, and the scan/build must keep the symlinked framework modulemap path while using overlay-resolved `copy/FW.h` and `copy/Header.h` as `file-deps`.
