# Research: sources/llvm-project/clang/test/ClangScanDeps/implicit-target.c

Source group: `group-005100-ca82a228f4b1`
Grouped report: `Docs/researches/groups/group-005100-ca82a228f4b1_research.md`

## `sources/llvm-project/clang/test/ClangScanDeps/implicit-target.c`
Driver-parsing test for implicit target deduction from executable name such as `x86_64-w64-mingw32-clang`. The JSON CDB is intentionally sparse/awkward; the expected scan result must include canonical `-triple x86_64-w64-windows-gnu`.
