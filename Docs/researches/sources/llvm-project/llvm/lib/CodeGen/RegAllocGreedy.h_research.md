# Research: sources/llvm-project/llvm/lib/CodeGen/RegAllocGreedy.h

Source group: `group-006300-4bfad6f00929`
Grouped report: `Docs/researches/groups/group-006300-4bfad6f00929_research.md`

## `sources/llvm-project/llvm/lib/CodeGen/RegAllocGreedy.h`
- Purpose: declaration surface for LLVM’s greedy optimized-build register allocator, exposing the pass object `RAGreedy` plus its internal state/callback interfaces.
- Important symbols: `RAGreedy`, `ExtraRegInfo` (tracks `LiveRangeStage` and anti-eviction `Cascade` numbers), `GlobalSplitCandidate`/`BundleCand` for region splitting, `RAGreedyStats` for loop/block spill-copy reporting, and many `try*` helpers for assign/evict/split/recolor decisions.
- Dependencies: heavily coupled to `LiveIntervals`, `LiveRegMatrix`, `VirtRegMap`, `SplitKit`, `Spiller`, `SpillPlacement`, `RegisterClassInfo`, and the advisor interfaces `RegAllocEvictionAdvisor` / `RegAllocPriorityAdvisor`.
- Integration role: this is the hub API for greedy RA; it exposes enough state for advisor plugins while also acting as a `LiveRangeEdit::Delegate`, so interval edits, queueing, splitting, eviction, and recoloring all flow through one allocator object.
- Risks and study notes: most behavior is stateful and cross-cutting (`Queue`, `ExtraInfo`, split caches, broken hints, cutoff flags), so correctness depends on strict lifecycle/reset discipline in `run`/`releaseMemory`; useful reading order is `selectOrSplit*`, `tryLastChanceRecoloring`, then the `LiveRangeEdit` delegate callbacks.
