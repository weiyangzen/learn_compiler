# Research: sources/llvm-project/llvm/include/llvm/Support/NVVMAttributes.h

Source group: `group-006236-e0573864522b`
Grouped report: `Docs/researches/groups/group-006236-e0573864522b_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/NVVMAttributes.h`
- Purpose: centralizes canonical NVVM attribute names as `constexpr StringLiteral` constants under `llvm::NVVMAttr` for GPU-related function/parameter metadata.
- Key symbols: `MaxNTID`, `ReqNTID`, `ClusterDim`, `MaxClusterRank`, `MinCTASm`, `MaxNReg`, `BlocksAreClusters`, `GridConstant`; all are compile-time string identifiers only.
- Dependencies/integration/risk: depends only on `StringRef.h`; low-level shared vocabulary header for IR/attribute producers and consumers. Risk is string drift if a producer bypasses these constants and hardcodes spellings elsewhere.
