# Research: sources/llvm-project/clang/test/CodeGen/2009-06-18-StaticInitTailPadPack.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2009-06-18-StaticInitTailPadPack.c`
Purpose: compile-only regression for packed structs nested in constant globals with tail padding. Important symbols are `Bar`, `Baz`, `Qux`, and `const struct Qux Bork`; risk is padding treatment under `#pragma pack(2)`.
