# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_hard.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_hard.c`
Purpose: tests paste/rescan behavior when pasted tokens interact with later macro expansion. Important symbols are `a(n) aaa ## n`, later `a(n) n ## aaa`, and macro `baaa xx`. Integration role: confirms some tokens expand before/after pasting exactly as the standard rescan rules require. Study note: comments document the expected asymmetry: `2` expands, `b` sometimes does not.
