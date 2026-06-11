# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-constraints.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/inline-asm-constraints.c`
- Purpose: positive coverage for LoongArch-specific inline-asm constraints on registers, memory operands, and immediates.
- Important symbols/integration: constraints `f`, `k`, `l`, `m`, `q`, `I`, `J`, `K`, `ZB`, `ZC` across functions `test_*`; IR checks inspect generated asm constraint strings like `"*^ZB"` and `"*m"`. Risk: inline-asm lowering is syntax-sensitive, so even cosmetic normalization can break these tests.
