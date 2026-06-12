# Research: sources/linux/tools/lib/perf/include/internal/xyarray.h

## Purpose
Defines a compact two-dimensional array helper used by libperf for CPU/thread indexed storage.

## Important APIs/Data Structures
`struct xyarray` stores row size, entry size, entry count, max X/Y dimensions, and an 8-byte-aligned flexible `contents` buffer. Declares `xyarray__new`, `xyarray__delete`, and `xyarray__reset`. Inline helpers are `__xyarray__entry`, bounds-checked `xyarray__entry`, `xyarray__max_y`, and `xyarray__max_x`.

## Control Flow
The unchecked entry helper computes `contents + x * row_size + y * entry_size`. The checked helper returns NULL when either coordinate is out of range. Max helpers return stored dimensions.

## Dependencies
Includes `linux/compiler.h` for alignment and `sys/types.h` for `size_t`.

## Integration Points
Used by evsel fd, mmap, and sample-id matrices where X is usually CPU map index and Y is thread index.

## Risks
Unchecked access assumes validated coordinates. Allocation must avoid integer overflow in row and total size calculations. Consumers need to handle NULL from the checked accessor.

## Test/Build Signals
Tests should verify allocation dimensions, entry address layout, reset zeroing semantics, bounds checks, alignment, and deletion safety.
