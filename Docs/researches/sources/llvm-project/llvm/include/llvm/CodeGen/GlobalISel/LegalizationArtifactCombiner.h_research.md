# Research: sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegalizationArtifactCombiner.h

Source group: `group-006171-92f6434b9da3`
Grouped report: `Docs/researches/groups/group-006171-92f6434b9da3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/GlobalISel/LegalizationArtifactCombiner.h`
- Purpose: helper for removing legalization-introduced artifacts such as `G_TRUNC`, `G_[ZSA]EXT`, merges/unmerges, and related redundant structure.
- Important symbols/configuration: `LegalizationArtifactCombiner` holds `MachineIRBuilder`, `MRI`, `LegalizerInfo`, optional `GISelValueTracking *VT`; major combines include `tryCombineAnyExt/ZExt/SExt/Trunc/UnmergeValues/Extract`; nested `ArtifactValueFinder` traces source bits through merges, unmerges, inserts, extends, truncs, and undef.
- Dependencies: depends heavily on `GenericMachineInstrs`, `MIPatternMatch`, `Utils`, `LegalizerInfo`, `GISelChangeObserver`, `MachineIRBuilder`, and `GISelValueTracking`.
- Integration role: local cleanup engine used after or during legalization to collapse mechanically introduced type-adjustment scaffolding and reduce later legalize/select burden.
- Risks: many transforms are legality-sensitive and observer-sensitive; the code eagerly deletes dead instructions in some recursive cases to avoid temporary MIR invalidity. Bit-range reasoning across merges/unmerges is subtle and easy to break.
- Study notes: this file is both peephole combiner and value-slicing utility. `ArtifactValueFinder` is the most conceptually important part if studying how GlobalISel reasons through artifact chains.
