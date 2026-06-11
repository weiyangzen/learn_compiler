# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-alignment.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-alignment.c`
Purpose: AIX ABI alignment test for globals, byval/sret structs, and scalar memory accesses; key symbols are global `double d`, `StructDouble`, `retDouble`, `bar`, and `foo`, with checks showing 8-byte global alignment, bitness-specific `byval` alignment, and only 4-byte alignment on `double*` loads/stores in `foo`; integration role is pinning AIX-specific ABI lowering decisions visible in IR; risk/study note: the mixed 8-byte object alignment versus 4-byte pointer access alignment is the main study point.
