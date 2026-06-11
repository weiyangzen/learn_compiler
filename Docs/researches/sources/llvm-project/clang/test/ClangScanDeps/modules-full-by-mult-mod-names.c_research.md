# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mult-mod-names.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-full-by-mult-mod-names.c`
Positive multi-root by-name scan. Requesting `root,root1,direct` should produce a merged module set where shared dependency `direct -> transitive` is represented once per hash, and no TU section is needed.
