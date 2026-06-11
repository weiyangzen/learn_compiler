# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-module-map-path.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-context-hash-module-map-path.c`
Ensures modulemap path spelling participates in the context hash. Renaming `module.modulemap` to `module.map` between scans must change both module command line and resulting hash, even though the logical module contents are unchanged.
