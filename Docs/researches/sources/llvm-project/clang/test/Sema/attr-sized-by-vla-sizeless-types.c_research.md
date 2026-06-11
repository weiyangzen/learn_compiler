# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-vla-sizeless-types.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-vla-sizeless-types.c`
Purpose: negative coverage for `sized_by` on arrays of sizeless SVE types. Like the `_or_null` version, it guards the pointer-only subject rule and array element completeness checks.
