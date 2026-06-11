# Research: sources/llvm-project/clang/test/CodeGen/mips-zero-sized-struct.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-zero-sized-struct.c`
Purpose: checks return ABI for zero-sized structs on MIPS O32/N32/N64. Key symbols/config: empty `T2`, global `T2_retval`, function `fn28`, and O32 `sret` vs N32/N64 direct `void`-like return signatures; integration role is zero-sized aggregate ABI coverage; study note is O32 treats the empty aggregate less aggressively than the newer ABIs.
