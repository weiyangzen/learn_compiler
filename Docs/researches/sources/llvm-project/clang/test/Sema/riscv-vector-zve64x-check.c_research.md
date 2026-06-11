# Research: sources/llvm-project/clang/test/Sema/riscv-vector-zve64x-check.c

Source group: `group-006056-8e97418c9a1a`
Grouped report: `Docs/researches/groups/group-006056-8e97418c9a1a_research.md`

## `sources/llvm-project/clang/test/Sema/riscv-vector-zve64x-check.c`
Checks the next feature tier, where `zve32x` is present but `zve64x` is not. It rejects narrow-LMUL combinations and 64-bit element/mask types that need `zve64x`. Good study material for RVV ELEN/LMUL gating.
