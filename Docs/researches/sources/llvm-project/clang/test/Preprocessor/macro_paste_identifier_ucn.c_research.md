# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_identifier_ucn.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_identifier_ucn.c`
Purpose: tests token pasting across an identifier and a universal character name under MS extensions. Important symbol is `CAT(a,b)` used to form `fooµ`. Integration role: validates UCN handling in pasted identifiers and emitted preprocessed text. Study note: this is one of the few tests where non-ASCII output is the intended result.
