# Research: sources/llvm-project/clang/test/CodeGen/unaligned-field.c

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/unaligned-field.c`
Purpose: ensures `__unaligned` on fields changes access alignment semantics, not layout. `struct A` and `A2` are checked only via IR type layout; risk is ABI layout regression.
