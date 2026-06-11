# Research: sources/llvm-project/clang/test/Sema/flexible-array-in-union.c

Source group: `group-006053-011995a268a7`
Grouped report: `Docs/researches/groups/group-006053-011995a268a7_research.md`

## `sources/llvm-project/clang/test/Sema/flexible-array-in-union.c`
GNU/Microsoft extension and initializer test for flexible arrays inside unions or otherwise-empty structs. Symbols `name1/name2/okay/flex_extension/not_at_end/i_f` cover accepted extensions, forbidden initialization of flexible array members in unions, and warnings for variable-sized fields not at the end. Integration role is layout plus initializer validation for nonstandard flexible-array placements.
