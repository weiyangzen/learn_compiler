# Research: sources/llvm-project/clang/test/ClangScanDeps/modules-byname-dup-module-decl-diag.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/modules-byname-dup-module-decl-diag.c`
Negative test for duplicate module declarations seen across separate module maps during by-name scanning. Scanning `B` first loads one `B`; scanning framework `A` later encounters another `B` declaration and must emit a clean redefinition diagnostic instead of returning malformed dependency data.
