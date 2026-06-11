# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_spacing2.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_spacing2.c`
Purpose: regression test for pasted register-like identifiers in assembly-ish text. Important symbols are `R1E %eax` and `epilogue(r1) movl r1 ## E;`. Integration role: checks paste result `%eax` is emitted as expected. Study note: tiny but ABI/tooling-relevant because it models inline assembly token construction.
