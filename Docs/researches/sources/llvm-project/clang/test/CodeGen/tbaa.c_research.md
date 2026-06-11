# Research: sources/llvm-project/clang/test/CodeGen/tbaa.c

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa.c`
Purpose: C-side scalar TBAA test for enums with inferred and explicit underlying types. `g0`–`g3` show `EnumAuto32`, `EnumAuto64`, `Enum16`, and `Enum8` loads/stores sharing the tag of their storage type width. Risk is wrong enum-to-underlying-type mapping in metadata generation.
