# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_c_block_comment.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_c_block_comment.c`
Purpose: negative test for forming `/*` via token paste. Important symbol is `COMM`, defined as `/ ## *`. Integration role: confirms invalid preprocessing token formation is diagnosed and does not consume the rest of the file; the trailing `#error EOF` must still fire. Study note: the second error is a recovery check.
