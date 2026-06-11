# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-return.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-return.c`
Purpose: AIX ABI return-convention test for small integers and enums across 32- and 64-bit modes; key symbols are `retVoid`, `retChar`, `retShort`, `retInt`, `retLongLong`, `retEnumChar`, and `retEnumInt`, with checks for `signext` appearing on AIX64 `int`/enum returns but not AIX32 `int`; integration role is locking frontend function signatures to the ABI; risk/study note: this is purely signature-level and does not inspect callsites.
