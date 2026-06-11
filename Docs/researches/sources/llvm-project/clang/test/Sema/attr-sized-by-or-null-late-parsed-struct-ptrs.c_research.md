# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-late-parsed-struct-ptrs.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-late-parsed-struct-ptrs.c`
Purpose: late-parsed `sized_by_or_null` coverage for struct member pointers. It mirrors the `sized_by` late-parsed file: declaration-position uses succeed where intended, type-position uses remain TODO/failing, and flexible-array/function-pointee restrictions are enforced.
