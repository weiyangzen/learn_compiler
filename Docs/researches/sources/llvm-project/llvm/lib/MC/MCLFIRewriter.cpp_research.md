# Research: sources/llvm-project/llvm/lib/MC/MCLFIRewriter.cpp

Source group: `group-006357-44c6dcd3c9d0`
Grouped report: `Docs/researches/groups/group-006357-44c6dcd3c9d0_research.md`

## `sources/llvm-project/llvm/lib/MC/MCLFIRewriter.cpp`
`MCLFIRewriter` provides shared helpers for target-specific instruction rewriting policies. It wraps context-based `error`/`warning` emission and exposes instruction-property queries (`isCall`, `isBranch`, `isIndirectBranch`, `isReturn`, `mayLoad`, `mayStore`) plus register-modification checks using `MCInstrDesc` and `MCRegisterInfo`. Integration-wise this is a convenience base for actual LFI rewrite implementations; correctness depends on target instruction descriptors accurately modeling side effects and defs.
