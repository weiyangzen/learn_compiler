# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-struct-ptrs.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-struct-ptrs.c`
Purpose: primary `sized_by` struct-member semantics test in normal parsing mode. It covers valid declaration/type-position examples, invalid function/flexible-array pointees, anonymous subobjects, nested pointers, and wrong-type applications; integration role is baseline bounds-safety annotation behavior, with explicit TODOs documenting currently-overpermissive type-position parsing.
