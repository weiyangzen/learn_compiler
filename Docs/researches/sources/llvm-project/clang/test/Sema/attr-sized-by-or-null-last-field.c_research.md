# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-last-field.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-last-field.c`
Purpose: same semantic matrix as `attr-sized-by-last-field.c`, but for `sized_by_or_null(field)`. Integration role is bounds-safety validation for nullable buffers; risks and study points mirror `sized_by`, with the same nested-struct lookup and pointee-size restrictions.
