# Research: sources/llvm-project/llvm/include/llvm/Analysis/GenericDomTreeUpdaterImpl.h

Source group: `group-006158-9c6244c84a84`
Grouped report: `Docs/researches/groups/group-006158-9c6244c84a84_research.md`

## `sources/llvm-project/llvm/include/llvm/Analysis/GenericDomTreeUpdaterImpl.h`
- Purpose: template implementation for the generic updater’s recalculation, batching, debug dumping, validity checks, and critical-edge handling.
- Important symbols: `recalculate`, `applyUpdates`, `applyUpdatesPermissive`, `applyUpdatesImpl`, `isUpdateValid`, `dropOutOfDateUpdates`, `splitDTCriticalEdges`, `splitPDTCriticalEdges`, `dump`.
- Dependencies: `SmallBitVector`, `Debug`, CFG successor/predecessor iteration.
- Integration role: realizes the lazy-update algorithm, including separate progress indices for DT vs PDT and special handling for critical-edge splits.
- Risks/study notes: lazy-mode state machine is the key study target. `applyUpdatesPermissive` intentionally filters duplicate/invalid updates by inspecting current CFG; that is convenient but only safe because callers must preserve per-edge update order.
