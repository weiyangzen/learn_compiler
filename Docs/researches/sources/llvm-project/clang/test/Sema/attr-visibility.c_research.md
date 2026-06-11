# Research: sources/llvm-project/clang/test/Sema/attr-visibility.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-visibility.c`
Purpose: Darwin visibility/type_visibility semantic test. Important symbols cover legal visibilities (`test0`-`test2`), unsupported `protected`, mismatched redeclarations for structs/vars/functions (`test4`-`test7`), ignored typedef visibility, wrong target for `type_visibility`, non-string attribute arg, and pragma-applied visibility. Integration role: ensures declaration merging preserves visibility invariants; risk/study note: several diagnostics rely on earlier declaration notes.
