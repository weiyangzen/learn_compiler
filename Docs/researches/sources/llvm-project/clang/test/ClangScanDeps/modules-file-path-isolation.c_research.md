# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-file-path-isolation.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-file-path-isolation.c`
Symlink/path-isolation regression. `B.h` includes symlink `Z.h -> A.h`; scan-deps should attribute module `A` to real file `A.h` and avoid leaking symlink spelling from outside-module contexts into module-internal dependencies.
