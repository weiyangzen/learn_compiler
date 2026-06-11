# Research: sources/llvm-project/clang/test/CodeGen/mips-transparent-union.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-transparent-union.c`
Purpose: verifies that transparent unions follow the calling convention of their first member on MIPS64. Key symbols/config: `union either_pointer` with `transparent_union`, `foo`, `bar`, and expected `ptr` argument instead of union-like coercion/inreg handling; integration role is ABI lowering coverage for a GNU C extension; study note is this matters because MIPS N32/N64 integer promotion rules would otherwise distort pointer passing.
