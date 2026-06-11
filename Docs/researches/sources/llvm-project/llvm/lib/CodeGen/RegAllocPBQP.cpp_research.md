# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocPBQP.cpp

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocPBQP.cpp`
- Purpose: full implementation of the alternative PBQP-based register allocator, which repeatedly builds a PBQP graph, solves it, spills selected vregs, and reruns until allocation stabilizes.
- Important symbols/config: allocator registration via `RegisterPBQPRepAlloc("pbqp", ...)`; tuning flags `pbqp-coalescing` and debug-only `pbqp-dump-graphs`; pass class `RegAllocPBQP`; constraint classes `SpillCosts`, `Interference`, `Coalescing`; `PBQPVirtRegAuxInfo` changes spill-weight normalization.
- Dependencies: `LiveIntervals`, `VirtRegMap`, `Spiller`, `MachineBlockFrequencyInfo`, `MachineLoopInfo`, `MachineDominatorTree`, PBQP graph/solver APIs, and target hooks through `TargetSubtargetInfo::getCustomPBQPConstraints()`.
- Integration role: registered as a selectable regalloc backend; it converts LLVM liveness/register-class facts into PBQP node costs and interference/coalescing matrices, then maps solutions back into `VirtRegMap`.
- Risks: iterative spilling can cascade worklist growth; empty intervals are special-cased and assigned late; `initializeGraph` may pre-spill vregs with no legal physregs; the `FIXME` notes that the spiller still uses `DefaultVRAI` instead of PBQP-specific weighting; interference caching relies on allowed-register-set identity and local edge caches.
- Study notes: focus on `initializeGraph` for legal-register filtering, `Interference::apply` for sweep-line edge construction, and `mapPBQPToRegAlloc` for the spill/retry loop boundary.
