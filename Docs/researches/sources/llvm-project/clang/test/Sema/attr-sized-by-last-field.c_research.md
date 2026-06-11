# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-last-field.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-last-field.c`
Purpose: semantic checks for `sized_by(field)` on struct members, especially field lookup rules, same-struct requirements, integer-type requirements, and unsupported applications to arrays/non-pointers/function pointees. Important symbols are the many negative structs plus incomplete/void/function-pointer pointee examples; integration role is bounds-safety annotation validation, with risk around name lookup across anonymous/nested structs and late parsing.
