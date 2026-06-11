# Research: sources/llvm-project/clang/test/FixIt/attr-format.c

Source group: `group-005821-fe87a50a23da`
Grouped report: `Docs/researches/groups/group-005821-fe87a50a23da_research.md`

## `sources/llvm-project/clang/test/FixIt/attr-format.c`
Small parseable-fixit regression for `format` attribute arguments. It intentionally supplies wrong indices to `strftime` and `printf` format attributes and checks exact numeric replacement edits (`1 -> 0`, `10 -> 2`). Risk: attribute-argument diagnostics and fix-it source ranges are highly exacting but important for tooling.
