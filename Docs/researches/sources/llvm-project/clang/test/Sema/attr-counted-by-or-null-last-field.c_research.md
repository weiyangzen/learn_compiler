# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-last-field.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-or-null-last-field.c`
Purpose: validates `counted_by_or_null` field lookup and type restrictions for pointer members, with both immediate and late parsing modes. Important symbols are the many negative lookup cases (`not_found*`, `found_outside_of_struct`, `non_int_count`, `not_a_c99_fam`) plus accepted incomplete-pointer/function-pointer cases. Integration role: mirrors `counted_by` coverage but for the nullable variant, ensuring same-struct resolution and integer-count requirements are enforced. Study note: the self-referential flexible-array testcase intentionally diverges between immediate and late parsing diagnostics.
