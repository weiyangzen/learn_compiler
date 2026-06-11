# Research: sources/llvm-project/clang/test/ClangScanDeps/visible-modules.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/visible-modules.c`
Tests `-emit-visible-modules`, separating a top-level module’s dependency graph from the subset actually visible to the TU through explicit submodule import/export. Modules `visible`, `invisible`, and `transitive` under sysroot headers make the distinction concrete; the final compile failure checks scanner visibility agrees with actual semantic lookup.
