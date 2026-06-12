# Research: sources/gcc/libstdc++-v3/include/parallel/partition.h

## Purpose
This header provides parallel implementations of `std::partition`, `std::nth_element`, and `std::partial_sort` for random-access ranges.

## Important APIs/Data Structures
- `__parallel_partition(...)`: chunk-based parallel partition around a predicate.
- `__parallel_nth_element(...)`: repeated pivot partitioning until the target position is isolated.
- `__parallel_partial_sort(...)`: `nth_element` followed by sequential `std::sort` on the prefix.
- Uses `_RandomNumber` for pivot selection and `_Settings` fields such as `partition_chunk_size`, `partition_chunk_share`, and `nth_element_minimal_n`.
- Shared state includes volatile boundaries, leftover counters, and reservation arrays for chunk relocation.

## Control Flow
1. `__parallel_partition` initializes left/right borders over the input.
2. Inside an OpenMP region, threads reserve left and right chunks using atomic fetch-and-add operations.
3. Threads swap mispartitioned elements within their local chunks.
4. Remaining partial chunks are counted, reserved, and moved into the correct side with `swap_ranges`.
5. After the parallel phase, a sequential cleanup loop finalizes the middle region and returns the split point.
6. `__parallel_nth_element` repeatedly picks a random pivot, partitions around it, optionally expands across equal elements, then narrows the active subrange.
7. Once the range is small enough, it falls back to sequential `nth_element`.

## Dependencies
- `parallel/basic_iterator.h`, `parallel/sort.h`, and `parallel/random_number.h`.
- `<bits/stl_algo.h>` for sequential helpers and `std::sort`.
- OpenMP atomics and barriers through support primitives exposed by parallel compatibility headers included transitively.

## Integration Points
- `quicksort.h` builds on `__parallel_partition`.
- Runtime thresholds and chunk sizing come from `_Settings`.
- The predicate adapters `__binder1st`, `__binder2nd`, and negation helpers connect this file to comparator infrastructure elsewhere in libstdc++ parallel mode.

## Risks
- The partition algorithm is synchronization-heavy and sensitive to atomic correctness.
- It uses `volatile` and custom atomic helpers, which can be fragile across platforms or memory models.
- Pathological pivot choices can still hurt `nth_element`, although randomization reduces the chance.
- Requires random-access iterators throughout.

## Test/Build Signals
- OpenMP pragmas make parallel-enabled builds mandatory for intended behavior.
- Assertion blocks validate reservation bookkeeping when parallel assertions are enabled.
- Useful tests would include duplicate-heavy inputs, already partitioned ranges, adversarial pivot distributions, and correctness around the returned split position.
