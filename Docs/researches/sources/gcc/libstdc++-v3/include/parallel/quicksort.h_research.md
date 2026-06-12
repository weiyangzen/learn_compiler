# Research: sources/gcc/libstdc++-v3/include/parallel/quicksort.h

## Purpose
This header implements an unbalanced in-place parallel quicksort for GNU parallel mode.

## Important APIs/Data Structures
- `__parallel_sort_qs_divide(...)`: samples elements, sorts samples, chooses a pivot, and partitions the range.
- `__parallel_sort_qs_conquer(...)`: recursive divide-and-conquer quicksort driver.
- `__parallel_sort_qs(...)`: top-level entry that caps thread count by range size.
- Uses `_Settings::sort_qs_num_samples_preset` and `__parallel_partition(...)`.

## Control Flow
1. The public helper `__parallel_sort_qs` computes range length and limits thread count.
2. `__parallel_sort_qs_conquer` stops on trivial ranges or single-thread execution.
3. It splits the available thread budget between left and right subproblems, preferring the left side when odd.
4. `__parallel_sort_qs_divide` samples evenly spaced elements, sorts the samples sequentially, and selects a pivot based on the desired global rank.
5. The range is partitioned in parallel around the pivot.
6. Two OpenMP sections recurse on the left and right partitions.

## Dependencies
- `parallel/parallel.h` for settings and common support.
- `parallel/partition.h` for the actual partition primitive.
- Sequential sorting is delegated to `__gnu_sequential::sort`.
- Uses placement new and manual destruction for the temporary sample buffer.

## Integration Points
- Selected indirectly from `sort.h` when the active sort algorithm is `QS` or when a `quicksort_tag` is used.
- Shares the partitioning backend and comparator adapters from the broader parallel subsystem.

## Risks
- The algorithm is explicitly unbalanced; bad pivots can lead to poor recursion shape and workload skew.
- It is not stable.
- Manual temporary object management means exception safety is limited if sample construction or comparison throws.

## Test/Build Signals
- OpenMP sections are required for actual parallel recursion.
- Sampling behavior is configurable through `_Settings`.
- Tests should cover small ranges, duplicate-heavy inputs, already sorted input, reverse-sorted input, and nontrivial comparators.
