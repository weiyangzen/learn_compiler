# Research: sources/llvm-project/clang/test/CodeGen/LoongArch/bitint.c

Source group: `group-005164-ecc560b816fc`
Grouped report: `Docs/researches/groups/group-005164-ecc560b816fc_research.md`

## `sources/llvm-project/clang/test/CodeGen/LoongArch/bitint.c`
- Purpose: checks `_BitInt(N)` size/alignment and ABI passing/return rules on LoongArch32 vs LoongArch64 for widths 7, 65, and 129.
- Important symbols/integration: declarations `pass_BitInt*`, functions `example_BitInt` and `return_large_BitInt*`, `-fexperimental-max-bitint-width=1024`, and target-dependent transitions between direct scalar passing and by-reference temporaries. Risk: `_BitInt` ABI support is subtle and evolving; the width 65 case is especially informative because LA32 and LA64 classify it differently.
