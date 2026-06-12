# Research: sources/linux/drivers/md/dm-vdo/indexer/radix-sort.h

## Purpose

This header declares the reusable UDS radix sorter and documents the algorithm choice: American Flag sort adapted from "Engineering Radix Sort."

## Important APIs/Data Structures

It exposes opaque `struct radix_sorter` and declares `uds_make_radix_sorter`, `uds_free_radix_sorter`, and `uds_radix_sort`. The sort input is an array of `const unsigned char *` keys plus count and fixed key length.

## Control Flow

Callers allocate a sorter for the maximum key count they expect, call `uds_radix_sort` one or more times on pointer arrays whose keys all have the same byte length, then free the sorter. Sorting rearranges pointers, not key bytes.

## Dependencies

The header has no includes beyond its include guard and relies on common kernel/UDS definitions being available to users for `__must_check` and integer types.

## Integration Points

It is intended as a utility for other indexer structures that need key ordering without allocating a full sorter per call. Its opaque type keeps implementation details local to `radix-sort.c`.

## Risks

Callers must allocate the sorter with a capacity at least as large as future calls and must not expect stable ordering. All key pointers must address at least `length` bytes.

## Test/Build Signals

Build signals include prototype compatibility with implementation and users. Runtime checks should verify pointer ordering against `memcmp` and invalid count handling.
