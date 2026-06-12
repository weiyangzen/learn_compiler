# Research: sources/llvm-project/flang/include/flang/Lower/IntervalSet.h

## Purpose
`IntervalSet.h` provides a small interval-merging utility used to refine pseudo-offset ranges of front-end symbols into groups of aliasing variables, notably for equivalence-like storage analysis.

## Important APIs/Data Structures
- `IntervalSet::MAP` maps lower bounds to upper bounds.
- `merge(lo, up)` inserts a closed interval and fuses overlapping intervals.
- `find(pt)` returns the interval containing a point, or `end`.
- Iteration helpers expose the underlying ordered interval map.

## Control Flow
`merge` asserts `lo <= up`, handles empty maps, locates the first interval not before `lo`, checks containment or insertion between neighbors, and calls `fuse` when overlapping intervals must be collapsed. `fuse` erases the overlapping range and reinserts a single merged interval. `find` uses `lower_bound`, exact match, and previous interval checks.

## Dependencies
The header uses only `<cassert>` and `<map>`.

## Integration Points
PFT variable collection and alias/equivalence grouping can use this structure to combine storage intervals before producing aggregate stores or alias mappings.

## Risks
Intervals are closed and overlap-based; adjacent but non-overlapping intervals are not necessarily merged unless their endpoints overlap. Off-by-one mistakes by callers passing sizes as upper bounds rather than inclusive upper endpoints would corrupt alias grouping.

## Test/Build Signals
Unit-style tests should cover empty insertion, insertion before/after existing intervals, containment, multi-interval fusion, point lookup on boundaries, and non-overlapping adjacent intervals.
