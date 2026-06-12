# Research: sources/gcc/libstdc++-v3/include/parallel/random_shuffle.h

## Purpose
This header implements a cache-aware parallel `random_shuffle` based on distributing elements into random bins and recursively shuffling within those bins.

## Important APIs/Data Structures
- `_BinIndex`: compact bin identifier type.
- `_DRandomShufflingGlobalData<_RAIter>`: shared state containing source iterators, temporary arrays, bin ownership, distribution tables, and chunk starts.
- `_DRSSorterPU<_RAIter, _RandomNumberGenerator>`: per-thread metadata.
- Key functions:
  - `__parallel_random_shuffle_drs_pu(...)`
  - `__round_up_to_pow2(...)`
  - `__parallel_random_shuffle_drs(...)`
  - `__sequential_random_shuffle(...)`
  - `__parallel_random_shuffle(...)`

## Control Flow
1. The top-level function computes `__n` and dispatches to the DRS implementation.
2. The DRS setup chooses a power-of-two bin count using cache and TLB heuristics from `_Settings`.
3. Threads receive input chunks and owned bin ranges.
4. Each thread assigns local elements to random bins, records per-bin counts, and participates in a prefix-sum phase over distribution tables.
5. Elements are placement-new constructed into thread-local temporary buffers for their destination bins.
6. Each owned bin is shuffled internally, then copied back into the shared source range.
7. The sequential helper mirrors the same bucketization idea recursively for single-thread or sub-bin shuffles.

## Dependencies
- `<bits/stl_numeric.h>` for `partial_sum`.
- `parallel/parallel.h` and `parallel/random_number.h`.
- `_Settings` cache and TLB size fields strongly influence behavior.
- OpenMP teams and barriers coordinate distribution and redistribution.

## Integration Points
- Exposes `__parallel_random_shuffle` as the internal backend for parallel-mode `random_shuffle`.
- Reuses `_RandomNumber` for both top-level seeding and intra-bin random choices.
- Sequential fallback still uses the same cache-oriented structure instead of a simple Fisher-Yates-only implementation.

## Risks
- Heavy temporary allocation and manual object lifetime management increase exception-safety and memory-pressure risk.
- Correctness depends on careful prefix-sum bookkeeping across a 2D distribution matrix.
- The algorithm is tuned around cache/TLB heuristics that may age poorly on newer hardware.

## Test/Build Signals
- Requires OpenMP for the parallel path.
- Settings such as `L1_cache_size`, `L2_cache_size`, and `TLB_size` act as build-time-visible performance signals.
- Good tests would validate permutation preservation, deterministic outcomes under fixed seeds, and behavior on tiny, huge, and non-power-of-two sizes.
