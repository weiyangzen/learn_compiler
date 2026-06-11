# Research: sources/llvm-project/clang/test/Sema/attr-cfi-salt.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-cfi-salt.c`
Purpose: validates `cfi_salt` under `-fsanitize=kcfi` for declarations, typedefs, redeclarations, and function pointer compatibility. Important cases: macro `__cfi_salt`, matching vs conflicting salts on repeated declarations (`foo`, `baz_fn`, `mux_fn`, `quux_t`), GNU and C++11 attribute spellings, and K&R rejection under `KNR`. Integration role: this is ABI-relevant because the salt becomes part of the function type, so redeclarations and pointer assignments must match exactly. Risks/study notes: the FIXME shows unresolved policy on stacked salts; K&R functions are explicitly rejected.
