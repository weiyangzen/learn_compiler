# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-vla-sizeless-types.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-vla-sizeless-types.c`
Purpose: negative test showing `sized_by_or_null` does not apply to arrays, especially arrays of sizeless SVE types. It is a small guard against mixing pointer-only bounds annotations with VLA/sizeless array forms.
