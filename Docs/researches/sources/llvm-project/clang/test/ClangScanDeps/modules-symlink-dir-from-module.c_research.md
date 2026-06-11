# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-from-module.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-symlink-dir-from-module.c`
Non-incremental counterpart ensuring a module’s chosen modulemap path is determined by its own dependency graph, not by unrelated symlinked imports elsewhere. `Foo` should reference `include/module/module.modulemap` even though `other.h` also includes `symlink-to-module/mod.h`; the risk being guarded is path pollution from external graph branches.
