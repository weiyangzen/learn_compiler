# Research: sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-struct-ptrs-sizeless-types.c

Source group: `group-006049-6f7c267cfa1e`
Grouped report: `Docs/researches/groups/group-006049-6f7c267cfa1e_research.md`

## `sources/llvm-project/clang/test/Sema/attr-sized-by-or-null-struct-ptrs-sizeless-types.c`
Purpose: ARM64-specific negative test proving `sized_by_or_null` rejects pointers to sizeless element types like `__SVInt8_t`, and also rejects use on a raw sizeless field. Integration role is bounds-safety interaction with SVE sizeless types.
