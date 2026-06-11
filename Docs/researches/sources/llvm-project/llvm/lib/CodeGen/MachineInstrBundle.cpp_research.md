# Research: sources/llvm-project/llvm/lib/CodeGen/MachineInstrBundle.cpp

Source group: `group-006291-0e17ddb93ea9`
Grouped report: `Docs/researches/groups/group-006291-0e17ddb93ea9_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineInstrBundle.cpp`
- Purpose: bundle formation and teardown. It can remove synthetic `BUNDLE` headers (`unpackBundles`) and finalize grouped instructions into a single bundle header that summarizes visible defs/uses and memory effects.
- Important symbols/configuration: `unpackBundles`; legacy/new PM pass wrappers; `finalizeBundle` overloads; `finalizeBundles`; register analysis helpers `AnalyzeVirtRegInBundle`, `AnalyzeVirtRegLanesInBundle`, `AnalyzePhysRegInBundle`.
- Dependencies: uses `MIBundleBuilder`, `MachineInstrBuilder`, `TargetInstrInfo`, `TargetRegisterInfo`, `MachineFunctionPass`, and PM plumbing. Bundling depends on per-instruction flags such as `BundledPred/BundledSucc`, kill/dead bits, tied operands, and memoperands.
- Integration role: this is the normalization layer between a sequence of bundled instructions and the synthetic `BUNDLE` instruction that later passes can reason about. It also preserves summary defs/uses, frame flags, and merged memrefs on the header.
- Risks: `finalizeBundle` rewrites operand semantics by setting `isInternalRead`, synthesizing implicit defs/uses, and recreating tied constraints; if the underlying instructions have unusual operand ordering or incomplete flags, bundle summaries can misrepresent real dependencies.
- Study notes: focus on how local defs/extern uses are collected and promoted to the bundle header. The distinction between internal reads, dead defs, killed uses, and tied virtual operands is the key semantic payload.
