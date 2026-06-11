# Research: sources/llvm-project/clang/test/CodeGen/unaligned-struct-copy.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unaligned-struct-copy.c`
Purpose: verifies that field stores and whole-struct copies through `__unaligned struct S1 *` use byte alignment. `test1` and `test2` check both scalar member access and aggregate copy on multiple targets/languages; risk is optimization reintroducing naturally aligned accesses.
