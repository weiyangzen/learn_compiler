# Research: sources/llvm-project/clang/test/ClangScanDeps/module-in-stable-dir-by-name.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/module-in-stable-dir-by-name.c`
By-name module scan for a sysroot/include path considered stable. The check is that JSON marks `SysA` with `"is-in-stable-directories": true`, preserving the modulemap/header path under `Sysroot/usr/include`.
