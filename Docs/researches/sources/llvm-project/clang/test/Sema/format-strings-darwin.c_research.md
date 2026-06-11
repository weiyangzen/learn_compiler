# Research: sources/llvm-project/clang/test/Sema/format-strings-darwin.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-strings-darwin.c`
Target-sensitive test for Darwin `%D/%U/%O` support under `-Wformat-non-iso`, and hard invalid-specifier behavior elsewhere. `test`, `testPrintf`, and `testScanf` compare ALLOWED Darwin/iOS behavior against non-Darwin targets, including suggested lowercase replacements. Integration role is target-specific format dialect handling.
