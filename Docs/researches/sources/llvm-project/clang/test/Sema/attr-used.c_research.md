# Research: sources/llvm-project/clang/test/Sema/attr-used.c

Source group: `group-006050-66f91380c3d0`
Grouped report: `Docs/researches/groups/group-006050-66f91380c3d0_research.md`

## `sources/llvm-project/clang/test/Sema/attr-used.c`
Purpose: validates `used` attribute placement on declarations and definitions. `l0/l1` show it is ignored on non-definitions, struct `s` and local `b` show invalid targets, while global `a` and static function `f0` are accepted. Integration role: protects emission-related attribute applicability before IR generation.
