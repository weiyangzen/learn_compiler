# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_empty.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_empty.c`
Purpose: tests token pasting where one or both sides are empty macro arguments. Important symbols are `FOO`, `FOO2`, `FOO3`, and nested `FOO4`. Integration role: validates placemarker collapse and correct retention of surviving tokens. Study note: `FOO4(,FOO4(,))` is the interesting nested-empty case.
