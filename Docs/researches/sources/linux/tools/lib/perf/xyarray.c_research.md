# Research: sources/linux/tools/lib/perf/xyarray.c

## Purpose

`xyarray.c` implements a compact two-dimensional array helper used by libperf internals for fixed-size entries indexed by x and y dimensions.

## Important APIs and Data Structures

The file implements `xyarray__new()`, `xyarray__reset()`, and `xyarray__delete()`. The internal `struct xyarray` fields populated here include `entry_size`, `row_size`, `entries`, `max_x`, `max_y`, and the trailing `contents` storage.

## Control Flow

`xyarray__new()` computes row size from `ylen * entry_size`, allocates one zeroed block large enough for metadata plus all rows, and fills dimension metadata on success. `xyarray__reset()` zeroes the entire contents area based on entry count and size. `xyarray__delete()` frees the allocation.

## Dependencies

The file depends on `internal/xyarray.h` for the structure definition, `linux/zalloc.h` for zeroed allocation, `stdlib.h` for free, and `string.h` for reset clearing.

## Integration Points

Although this file does not show callers, the helper naturally supports per-CPU/per-thread matrices such as file descriptors, mmap bases, or counts inside libperf internals. Its dimensions match the two-axis shape used by perf CPU and thread maps.

## Risks

There is no explicit overflow checking for `ylen * entry_size` or `xlen * row_size`, so callers must pass sane dimensions. Reset assumes `xy` is non-null and initialized. Indexing safety depends on helper accessors in the internal header.

## Test and Build Signals

Build success confirms the implementation matches the internal structure layout. Runtime signals should include successful allocation for expected x/y dimensions, zeroed contents after new and reset, and no leaks after delete.
