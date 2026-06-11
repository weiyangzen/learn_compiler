# Research: sources/llvm-project/llvm/lib/Target/BPF/BPFSubtarget.cpp

Source group: `group-006494-f88cd6d60e69`
Grouped report: `Docs/researches/groups/group-006494-f88cd6d60e69_research.md`

## `sources/llvm-project/llvm/lib/Target/BPF/BPFSubtarget.cpp`
Constructs the BPF subtarget and derives feature flags from CPU strings and command-line disables. `initSubtargetFeatures` hardcodes CPU tiers `v1`..`v4` and enables extensions cumulatively (`HasJmpExt`, `HasJmp32`, `HasAlu32`, `HasLdsx`, `HasMovsx`, `HasBswap`, `HasSdivSmod`, `HasGotol`, `HasStoreImm`, `HasLoadAcqStoreRel`, `HasGotox`), while `initializeEnvironment` clears everything first. The constructor wires together `InstrInfo`, `FrameLowering`, `TLInfo`, SelectionDAG info, and GlobalISel pieces (`BPFCallLowering`, `BPFLegalizerInfo`, `BPFRegisterBankInfo`, selector). This file is the feature switchboard for the whole backend; many later legality and pattern choices depend directly on these booleans.
