# Research: sources/llvm-project/llvm/lib/Target/CSKY/CSKYSubtarget.cpp

Source group: `group-006497-f6db93fdfb38`
Grouped report: `Docs/researches/groups/group-006497-f6db93fdfb38_research.md`

## `sources/llvm-project/llvm/lib/Target/CSKY/CSKYSubtarget.cpp`
- Purpose: initializes per-function subtarget state and constructs owned lowering components.
- Important symbols/configuration: `initializeSubtargetDependencies` hard-resets a large matrix of booleans before `ParseSubtargetFeatures`, constructor builds `FrameLowering`, `InstrInfo`, `TLInfo`, and `TSInfo`, and `useHardFloatABI()` reconciles target-option ABI with subtarget defaults.
- Dependencies: generated `CSKYGenSubtargetInfo.inc`, `CSKYSelectionDAGInfo`, and target-lowering/frame-lowering classes.
- Integration role: this is the authoritative source of feature bits and subtarget-owned helper objects. Every later instruction predicate or feature query depends on this initialization being correct.
- Risks: the feature reset list is long and manual; newly added booleans are easy to forget, causing state leakage across subtargets. `useHardFloatABI()` can override parsed defaults based on `TargetOptions`, so ABI behavior is not solely feature-string driven.
- Study notes: the first function is the key. It shows exactly which backend capabilities are modeled as booleans and which ones are expected to come from generated feature parsing.
