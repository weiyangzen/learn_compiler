# Research: sources/llvm-project/llvm/include/llvm/ADT/IntervalTree.h

Source group: `group-006153-510c2219af0a`
Grouped report: `Docs/researches/groups/group-006153-510c2219af0a_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/IntervalTree.h`
- Purpose: immutable interval-index structure for closed intervals `[Left, Right] -> Value`; optimized for bulk `insert()` followed by one-time `create()` and point queries via `find()` / `getContaining()`.
- Key pieces: `IntervalData` stores endpoints/value and closed-interval predicates; `IntervalTree` builds `IntervalNode` objects with a median `MiddlePoint`, plus global `IntervalsLeft` / `IntervalsRight` buckets sorted by left asc / right desc; custom `find_iterator` walks only nodes/bucket prefixes that can still contain the query point.
- Dependencies / role / risks: uses `SmallVector`, `BumpPtrAllocator`, `raw_ostream`, `format`; fits compiler analyses that need cheap overlap checks after preprocessing. Visible risks: no deletion/rebalancing, `PointT`/`ValueT` are intentionally restricted, `create()` on an empty interval set looks fragile because `EndPoints.size() - 1` underflows before passing to `createTree()`, and query order is only weakly defined unless `sortIntervals()` is applied.
