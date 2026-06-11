# Research: sources/llvm-project/llvm/lib/CodeGen/SplitKit.h

Source group: `group-006312-6fb76c0ee65c`
Grouped report: `Docs/researches/groups/group-006312-6fb76c0ee65c_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/SplitKit.h`
Purpose: declares the reusable analysis/editing API for live-range splitting.

Important symbols/config:
- `InsertPointAnalysis`: API for first/last legal insertion points in a block, with EH-aware behavior.
- `SplitAnalysis::BlockInfo`: summarizes one live block’s first/last use, first def, and live-in/live-out state.
- `SplitAnalysis` public queries: `getUseSlots`, `getUseBlocks`, `getThroughBlocks`, `looksLikeLoopIV`, `shouldSplitSingleBlock`, `getLastSplitPoint`.
- `SplitEditor` public editing API and `ComplementSpillMode` enum.
- Internal maps worth understanding from the interface: `RegAssign` maps slot ranges to interval indices; `Values` maps `(RegIdx, ParentVNI)` to simple/complex/forced state.

Dependencies/integration:
- Header ties together `LiveIntervals`, `LiveIntervalCalc`, `SlotIndexes`, machine CFG structures, and regalloc support classes.
- Serves as the contract used by regalloc implementations that want to split intervals without reproducing low-level SSA/liveness repair logic.

Risks:
- API is stateful: callers must respect `reset`/`openIntv`/`finish` sequencing.
- Many methods rely on the currently analyzed parent interval; misuse across intervals would be invalid.
- Complement interval semantics are nontrivial and materially change resulting liveness/copy patterns.

Study notes:
- This header is the best map of responsibilities before diving into `SplitKit.cpp`.
- The comments on `ComplementSpillMode` explain the main design tradeoff of the implementation.
- Public high-level helpers (`splitSingleBlock`, `splitLiveThroughBlock`, `splitRegInBlock`, `splitRegOutBlock`) encode common CFG splitting patterns.
