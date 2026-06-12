# Research: sources/gcc/libstdc++-v3/include/parallel/multiway_merge.h

## Purpose
This header is the main implementation of sequential and parallel k-way merge for GNU parallel mode. It handles stable and unstable merges, sentinel and non-sentinel inputs, exact and sample-based partitioning, and specialized fast paths for small numbers of input sequences.

## Important APIs/data structures
- Iterator wrappers:
  - `_GuardedIterator`
  - `_UnguardedIterator`
- Specialized merge kernels:
  - `multiway_merge_3_variant`
  - `multiway_merge_4_variant`
  - loser-tree paths:
    - `multiway_merge_loser_tree`
    - `multiway_merge_loser_tree_unguarded`
    - `multiway_merge_loser_tree_sentinel`
- Traits and switches:
  - `_LoserTreeTraits`
  - `__multiway_merge_*_variant_sentinel_switch`
- Core engines:
  - `__sequential_multiway_merge`
  - `multiway_merge_sampling_splitting`
  - `multiway_merge_exact_splitting`
  - `parallel_multiway_merge`
- Public frontends:
  - `multiway_merge`
  - `stable_multiway_merge`
  - `multiway_merge_sentinels`
  - `stable_multiway_merge_sentinels`

## Control flow
- `__sequential_multiway_merge` computes total length, clamps requested output length, then dispatches by number of sequences:
  - 1 sequence: copy
  - 2 sequences: `__merge_advance`
  - 3 or 4 sequences: specialized unrolled kernels
  - k >= 5: loser-tree-based merge
- Exact splitting uses `multiseq_partition` to compute per-thread slice boundaries.
- Sampling splitting draws oversampled keys from each sequence, sorts them, and uses upper_bound to approximate thread slabs.
- `parallel_multiway_merge` drops empty sequences, computes split pieces in an OpenMP region, then lets each thread sequentially merge just its assigned chunks into the proper target offset.
- Public APIs choose between sequential and parallel paths based on sequence count, requested length, and `_Settings` thresholds.

## Dependencies
- `<vector>`
- `<bits/stl_algo.h>`
- `parallel/features.h`
- `parallel/parallel.h`
- `parallel/losertree.h`
- `parallel/multiseq_selection.h`
- Debug-only: `parallel/checkers.h`

## Integration points
- `merge.h` uses its two-sequence exact-splitting parallel engine.
- `multiway_mergesort.h` depends on both `multiway_merge` and `stable_multiway_merge`.
- Uses splitting helpers from `multiseq_selection.h` and tree implementations from `losertree.h`.

## Risks
- This is one of the most complex headers in the subset: many template switches, manual memory management, and multiple algorithm families coexist here.
- Sentinel variants require the caller to provide an extra readable element larger than all real elements.
- Stable and unstable paths differ in both semantics and implementation choices.
- The `sampling_tag` overload of non-stable `multiway_merge` appears to forward to `multiway_merge_exact_splitting` in this snapshot rather than the sampling splitter, which may be intentional optimization drift or a bug worth confirming.

## Test/build signals
- Assertion builds check sorted inputs and sorted merged output.
- Good coverage requires:
  - stable vs. unstable merges
  - sentinel vs. non-sentinel inputs
  - small k specialized kernels and large-k loser-tree paths
  - exact vs. sampling dispatch thresholds
