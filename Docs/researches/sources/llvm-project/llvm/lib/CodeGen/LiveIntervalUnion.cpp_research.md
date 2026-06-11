# Research: sources/llvm-project/llvm/lib/CodeGen/LiveIntervalUnion.cpp

Source group: `group-006285-0d865f9ccfcd`
Grouped report: `Docs/researches/groups/group-006285-0d865f9ccfcd_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/LiveIntervalUnion.cpp`
Purpose: implements `LiveIntervalUnion`, a coalesced union of live segments used to represent interference sets such as physical-register occupancy or congruence classes during allocation/coalescing.

Important symbols/configuration:
- `unify` inserts each segment from a `LiveRange` into the union map.
- `extract` removes a virtual register’s segments and asserts the stored owner matches.
- `clearAllSegmentsReferencing` is a full sweep fallback by register identity.
- `Query::collectInterferingVRegs` lazily walks a queried live range against the union and accumulates distinct interfering virtual registers.
- `LiveIntervalUnion::Array` manages bulk allocation/reinitialization of multiple unions.

Dependencies:
- Uses `LiveInterval`/`LiveRange`, target register printing, and the internal segment map iterator API.

Integration role:
- This is a core regalloc-side interference structure rather than a debug-specific component.
- It complements `LiveInterval` by turning many intervals into a searchable occupancy map for one physreg/class bucket.

Risks:
- `unify` assumes inserted ranges do not create illegal overlaps; correctness relies on caller discipline.
- `extract` assumes exact consistency between the union and the provided range.
- `Query::isSeenInterference` and the stored interference vector are linear-scan optimized for “small result” cases, not large ones.
- `clearAllSegmentsReferencing` is O(all union segments).

Study notes:
- The query object is stateful and incremental: first call initializes iterators, later calls continue scanning.
- `Tag` increments on mutation and is typically used by clients for cache invalidation/version checks.
- This file is much smaller than the others; the main thing to learn is the overlap-walk in `collectInterferingVRegs`.
