# Research: sources/gcc/libgomp/alloc.c

## Purpose
This file wraps low-level memory allocation for internal libgomp code and converts out-of-memory conditions into `gomp_fatal`, matching runtime paths that cannot propagate allocation failure.

## Important APIs/Data Structures
The important APIs are `gomp_malloc`, `gomp_malloc_cleared`, `gomp_realloc`, `gomp_aligned_alloc`, and `gomp_aligned_free`. There is no persistent state; platform feature macros select the concrete aligned-allocation primitive.

## Control Flow
Each wrapper calls the corresponding libc or platform allocator, normalizes alignment to at least pointer size, and aborts if the result is `NULL`. The manual aligned-allocation fallback over-allocates, rounds the returned address up, and stores the original base pointer immediately before the aligned pointer for later recovery.

## Dependencies
It depends on `libgomp.h`, libc allocation routines, and configure-time feature macros such as `HAVE_POSIX_MEMALIGN`, `HAVE_ALIGNED_ALLOC`, and `HAVE__ALIGNED_MALLOC`.

## Integration Points
These helpers are used throughout libgomp, including the allocator subsystem and affinity formatter. They form the "must succeed" allocation layer beneath higher-level OpenMP allocation APIs.

## Risks
The manual aligned fallback assumes space exists for bookkeeping before the aligned pointer and only works for power-of-two alignments. Any mismatch between allocation and free strategy would corrupt memory.

## Test/Build Signals
Successful builds on different hosts hinge on the correct feature macro path. Runtime signals include fatal-on-OOM behavior and correct freeing of aligned allocations across all selected backends.
