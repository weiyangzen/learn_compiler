# Research: sources/llvm-project/clang/test/Driver/aarch64-soft-float-abi.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/aarch64-soft-float-abi.c`
Purpose: validates when `-mabi=aapcs-soft` is allowed or rejected on AArch64 depending on whether FP/NEON are available. Important cases contrast `-march=...+nofp` and `-mgeneral-regs-only` against default hard-float setups. Risk/study: ABI-validation rather than target-feature parsing.
