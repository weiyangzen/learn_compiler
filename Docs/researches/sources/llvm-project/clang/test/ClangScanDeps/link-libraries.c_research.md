# Research: sources/llvm-project/clang/test/ClangScanDeps/link-libraries.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/link-libraries.c`
Module-by-name JSON test for propagated link metadata. Split module maps define framework-backed module `Framework` and module `transitive` with `link framework "libTransitive"`; scan output must surface `link-libraries` for those modules while preserving normal module dependency edges.
