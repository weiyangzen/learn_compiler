# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-transitive.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-transitive.c`
Verifies that transitive module dependencies are recorded, but only immediate modulemap references needed for the module build are passed on the command line. `first` depends on `second`, which depends on `third`; the check specifically forbids `-fmodule-map-file` for `third` in `first`’s command line while still tracking `second` as a module dep.
