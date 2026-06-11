# Research: sources/llvm-project/clang/test/CodeGen/mips-vector-return.c

Source group: `group-005770-f56b703faac1`
Grouped report: `Docs/researches/groups/group-005770-f56b703faac1_research.md`

## `sources/llvm-project/clang/test/CodeGen/mips-vector-return.c`
Purpose: validates vector return conventions on MIPS. Key symbols/config: `v4sf`, `v4df`, `v4i32`, O32 `sret` for some vectors, N64 `inreg { i64, i64 }` for 16-byte vectors, and larger 32-byte vectors always via `sret`; integration role is vector ABI return coverage; study note is integer vectors and FP vectors share the same size-driven ABI threshold.
