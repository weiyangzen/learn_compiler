# Research: sources/llvm-project/llvm/lib/CodeGen/SlotIndexes.cpp

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SlotIndexes.cpp`
Purpose: builds and maintains linear slot-numbering for machine instructions/basic blocks, used by liveness and register-allocation infrastructure.

Important symbols/config:
- `SlotIndexesAnalysis` / `SlotIndexesWrapperPass`: analysis frontends.
- `SlotIndexes::analyze`: assigns monotonically increasing indices, skipping debug/pseudo instructions, recording MBB start/end ranges and MI-to-index mappings.
- `indexList`: ordered backing list of `IndexListEntry`; sentinel first, blank separators between blocks.
- `mi2iMap`, `MBBRanges`, `idx2MBBMap`: core lookup structures.
- `removeMachineInstrFromMaps`, `removeSingleMachineInstrFromMaps`: invalidate mappings while preserving bundle invariants.
- `renumberIndexes`: local re-spacing when insertions exhaust available gap; may fall back to `packIndexes`.
- `repairIndexesInRange`: incremental repair after edits inside an MBB.

Dependencies/integration:
- Used by many CodeGen analyses/passes, especially live intervals and splitting.
- New PM printer pass exposes debug output; legacy wrapper preserves all.

Risks:
- Debug/pseudo instructions intentionally lack slot numbers; clients must not assume every MI is indexed.
- Bundle handling is subtle: only first bundled instruction owns the index.
- Incremental repair logic is iterator-sensitive and assumes synchronized traversal between MBB instructions and index list.

Study notes:
- Slot numbering granularity is instruction-distance based (`SlotIndex::InstrDist`) with subslots layered on top elsewhere.
- Blank entries between blocks simplify representing block boundaries and insertion room.
- `repairIndexesInRange` is the most maintenance-heavy part; study it alongside mutation sites in other passes.
