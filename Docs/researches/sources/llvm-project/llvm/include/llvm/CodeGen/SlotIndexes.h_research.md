# Research: sources/llvm-project/llvm/include/llvm/CodeGen/SlotIndexes.h

Source group: `group-006180-d8188db5afd5`
Grouped report: `Docs/researches/groups/group-006180-d8188db5afd5_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/SlotIndexes.h`
- Purpose: defines `SlotIndex` and `SlotIndexes`, the instruction-position numbering system used heavily by live interval analysis and register allocation.
- Important symbols: `SlotIndex` wraps an `IndexListEntry*` plus 2-bit slot (`Block`, `EarlyClobber`, `Register`, `Dead`). Distances are encoded in units of `Slot_Count`, with `InstrDist = 16`.
- `SlotIndexes` owns the index list, machine-instr-to-index map, MBB start/end ranges, and block lookup tables. It supports analysis construction, repair after CFG/MI edits, local/global renumbering, and both new/legacy pass-manager wrappers.
- Integration role: central dependency for `LiveIntervals`, liveness, bundle-aware instruction indexing, spill placement, and passes that mutate machine instructions while preserving register-allocation invariants.
- Risks: debug instructions are deliberately not indexed; bundled instructions share the bundle-start index; invalidating indexes without `repairIndexesInRange`, `insertMachineInstrInMaps`, `remove*FromMaps`, or `packIndexes` can corrupt later RA analyses.
- Binary-tool relevance: slot semantics distinguish early-clobber, normal def/use, and dead-def kill points, which directly affect interference and spill code decisions.
- Study note: understand `getInstructionIndex`, `getMBBStartIdx/EndIdx`, and the insert/remove/replace APIs first; those are the contracts most mutation passes rely on.
