# Research: sources/llvm-project/clang/test/Preprocessor/macro_paste_hashhash.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/macro_paste_hashhash.c`
Purpose: checks that `##` tokens can be manufactured and stringized through indirection. Important symbols are `hash_hash`, `mkstr`, `in_between`, `join`, and `FOO(x)`. Integration role: validates that the literal token sequence `##` can appear in macro arguments/output and survive through stringization. Study note: `FOO(##)` also confirms raw `##` tokens can be passed as arguments when not parsed as an operator in that context.
