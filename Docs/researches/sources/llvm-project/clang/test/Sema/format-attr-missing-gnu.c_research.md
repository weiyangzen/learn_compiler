# Research: sources/llvm-project/clang/test/Sema/format-attr-missing-gnu.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/format-attr-missing-gnu.c`
GNU C/GNU++ test for `-Wmissing-format-attribute` fix-its using GNU attribute syntax. Symbols `printf/vprintf`, function `f1`, and blocks `b1`-`b5` verify inferred `format(printf, ...)` attributes and parseable fix-it output. Integration role is diagnostic suggestion generation in GNU language modes.
