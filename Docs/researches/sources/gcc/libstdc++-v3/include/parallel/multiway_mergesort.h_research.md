# Research: sources/gcc/libstdc++-v3/include/parallel/multiway_mergesort.h

## Purpose
This header implements parallel multiway mergesort (PMWMS). It sorts per-thread chunks locally, computes a globally consistent partitioning of those sorted chunks, and merges each thread’s slice back into the original range.

## Important APIs/data structures
- Piece descriptor: `_Piece<_DifferenceTp>` with `_M_begin` / `_M_end`
- Shared state: `_PMWMSSortingData<_RAIter>`
  - `_M_num_threads`
  - `_M_source`
  - `_M_starts`
  - `_M_temporary`
  - `_M_samples`
  - `_M_offsets`
  - `_M_pieces`
- Sample helper: `__determine_samples`
- Split policies:
  - `_SplitConsistently<true, ...>` exact splitting
  - `_SplitConsistently<false, ...>` sample-based splitting
- Stability adapters:
  - `__possibly_stable_sort`
  - `__possibly_stable_multiway_merge`
- Main routines:
  - `parallel_sort_mwms_pu`
  - `parallel_sort_mwms`

## Control flow
- `parallel_sort_mwms` clamps thread count to at most `n`, allocates shared structures, and precomputes input chunk starts.
- Each thread in `parallel_sort_mwms_pu`:
  - copies its input chunk into temporary storage,
  - sorts it locally, stable or unstable depending on the template flag,
  - participates in a global split computation.
- Exact splitting uses `multiseq_partition` over the locally sorted buffers.
- Sampling splitting chooses per-chunk samples, sorts the global sample set, and uses lower_bound to cut each local sequence into mergeable slabs.
- Each thread builds a vector of the subsequences it must merge and calls stable or unstable multiway merge into the correct target offset.
- Temporary local buffers are destroyed after a barrier.

## Dependencies
- `<vector>`
- `parallel/basic_iterator.h`
- `<bits/stl_algo.h>`
- `parallel/parallel.h`
- `parallel/multiway_merge.h`

## Integration points
- Uses `multiway_merge.h` for the actual k-way merge phase.
- Uses `multiseq_partition` indirectly through exact split logic.
- Intended as one parallel sort backend selected elsewhere through settings/features.

## Risks
- The algorithm requires careful coordination of shared temporary buffers, sample storage, and per-thread piece boundaries.
- Extra memory usage is substantial because each thread copies its full chunk to temporary storage.
- Correctness and performance both depend on `_Settings::sort_mwms_oversampling`.
- `_M_offsets` is allocated in shared state but not visibly used in this file’s active logic, which may indicate leftover design scaffolding.

## Test/build signals
- Requires OpenMP and the multiway merge stack.
- High-value tests should cover stable and unstable modes, exact and sampling splits, and duplicate-heavy inputs where consistent partitioning matters.
