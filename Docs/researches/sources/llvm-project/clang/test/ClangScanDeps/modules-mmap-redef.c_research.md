# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-mmap-redef.c

Source group: `group-005101-b4af24102200`
Grouped report: `Docs/researches/groups/group-005101-b4af24102200_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-mmap-redef.c`
Negative test for duplicate module definitions inside one `module.modulemap`. The only real symbol is module `A`; the scan is invoked with `-module-names=A` and must surface a precise redefinition diagnostic with original-location note, making this a parser/error-reporting regression rather than a dependency-shape test.
