# Research: sources/llvm-project/clang/test/CodeGen/mips-vector-arg.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-vector-arg.c`
Purpose: checks how 16-byte vector arguments are passed on MIPS O32 and N64. Key symbols/config: `v4sf`, `v4i32`, functions `test_v4sf`/`test_v4i32`, and signatures coerced to integer registers with ABI-specific widths; integration role is vector ABI argument coverage; study note is vectors ride integer registers and obey ABI alignment caps instead of a distinct SIMD calling convention.
