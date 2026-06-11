# Research: sources/llvm-project/clang/test/CodeGen/2003-11-04-EmptyStruct.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-04-EmptyStruct.c`
Purpose: regression for assigning an empty struct compound literal to a field. Key symbols are `rwlock_t` and `fs->lock = (rwlock_t) { };`; risk is zero-sized aggregate copy handling.
