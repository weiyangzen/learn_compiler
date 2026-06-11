# Research: sources/llvm-project/llvm/lib/Target/LoongArch/LoongArch.h

Source group: `group-006520-d6115f0e5cf1`
Grouped report: `Docs/researches/groups/group-006520-d6115f0e5cf1_research.md`

## `sources/llvm-project/llvm/lib/Target/LoongArch/LoongArch.h`
Public internal header for the LoongArch backend’s top-level entrypoints. It declares machine-to-MC lowering helpers, pass factory functions, and pass initialization hooks used across codegen (`createLoongArchExpandAtomicPseudoPass`, `createLoongArchISelDag`, `initializeLoongArchAsmPrinterPass`, etc.). Its integration role is to give the backend’s C++ implementation files a shared contract without exposing implementation details; study note: this is the minimal map of pass names and lowering hooks.
