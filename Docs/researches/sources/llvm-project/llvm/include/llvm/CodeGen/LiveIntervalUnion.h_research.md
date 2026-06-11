# Research: sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervalUnion.h

Source group: `group-006173-d60274f726e3`
Grouped report: `Docs/researches/groups/group-006173-d60274f726e3_research.md`

## `sources/llvm-project/llvm/include/llvm/CodeGen/LiveIntervalUnion.h`
- Purpose: declares a union data structure for live segments from multiple live intervals, used to model interference/coalescing classes or physical-register occupancy.
- Important symbols: `LiveIntervalUnion`, underlying `IntervalMap<SlotIndex, const LiveInterval *>`, mutation APIs `unify`, `extract`, `clearAllSegmentsReferencing`, nested interference `Query`, and `Array` for per-regunit unions.
- Dependencies: `IntervalMap`, `LiveInterval`, `SlotIndexes`, `TargetRegisterInfo`; debug-only verification uses `SparseBitVector`.
- Integration role: key support structure for register allocators and coalescers that need fast overlap tests against sets of already-assigned intervals.
- Risks/invariants: the union expects constituent intervals to be disjoint “strong candidates for coalescing”; violations likely require value-based interference handling not expressed here. Query caching is keyed by a union `Tag`, so stale-tag misuse would yield wrong reuse.
- Study notes: focus on the two usage modes: whole-union mutation (`unify`/`extract`) and query-side interference detection (`checkInterference`, `interferingVRegs`). The `Array` wrapper shows intended scaling to regunits.
