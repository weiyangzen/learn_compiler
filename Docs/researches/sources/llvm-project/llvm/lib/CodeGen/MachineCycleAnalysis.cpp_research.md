# Research: sources/llvm-project/llvm/lib/CodeGen/MachineCycleAnalysis.cpp

Source group: `group-006290-4f74a99ddbba`
Grouped report: `Docs/researches/groups/group-006290-4f74a99ddbba_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/MachineCycleAnalysis.cpp`
- Purpose: instantiates and exposes machine-level cycle analysis (`GenericCycleInfo<MachineSSAContext>`) plus printer passes.
- Important symbols/configuration: explicit template instantiations for `GenericCycleInfo`/`GenericCycle`; `MachineCycleInfoWrapperPass`; `MachineCycleAnalysis`; `MachineCycleInfoPrinterLegacy`; helper `isCycleInvariant`.
- Dependencies: `MachineSSAContext`, `MachineRegisterInfo`, `TargetRegisterInfo`, `TargetInstrInfo`, `TargetSubtargetInfo`, and pass registration macros.
- Integration role: analysis pass for both legacy and new pass managers; invalidation treats CFG preservation as sufficient to keep results.
- Risks: `isCycleInvariant` is intentionally conservative around physical registers, live-ins at cycle entries, and virtual-register defs inside the cycle. Consumers should not assume it proves motion legality beyond these checks.
- Study notes: the file is mostly pass plumbing; the core behavior to inspect is `isCycleInvariant`, which encodes the practical hoistability test over MIR operands.
