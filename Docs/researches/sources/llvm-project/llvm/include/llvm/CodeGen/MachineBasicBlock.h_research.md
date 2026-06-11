# Research: sources/llvm-project/llvm/include/llvm/CodeGen/MachineBasicBlock.h

Source group: `group-006174-b1a454626014`
Grouped report: `Docs/researches/groups/group-006174-b1a454626014_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/MachineBasicBlock.h`
- Purpose: core machine CFG node and instruction list container, including CFG edges, probabilities, live-ins, layout metadata, EH/section attributes, and many mutation/query helpers.
- Important symbols: `RegisterMaskPair`, `MBBSectionID`, intrusive instruction list traits, successor/predecessor storage, live-in/live-out iterators, split/critical-edge APIs, symbol getters, debug-location search helpers, and GraphTraits specializations.
- Dependencies/integration: central integration point for machine passes, register liveness utilities, CFG analyses, MIR printing/parsing, layout, EH, profiling, and sectioning.
- Risks/study notes: many operations have hidden invariants (bundle integrity, successor probability normalization, live-in sorting, section/BBID immutability); splitting/updating APIs optionally coordinate with `LiveIntervals`, `LiveVariables`, dominator updaters, and loop info.
