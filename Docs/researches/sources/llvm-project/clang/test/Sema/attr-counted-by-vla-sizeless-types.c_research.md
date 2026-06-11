# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-vla-sizeless-types.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-vla-sizeless-types.c`
Purpose: validates that `counted_by` cannot sensibly annotate a flexible array of ARM SVE sizeless elements. Integration role: catches size-dependent array semantics that would be unsound for sizeless element types. Study note: both immediate and late-parse runs are included, but the failure is purely semantic.
