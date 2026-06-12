# Research: sources/linux/include/linux/iov_iter.h

## Purpose
This header provides low-level iteration helpers for advancing `struct iov_iter` over user buffers, iovecs, kernel vectors, bio vectors, folio queues, xarrays, and discard iterators. It presents segments to caller-provided step functions and updates iterator progress.

## Important APIs/Data Structures
Callback types are `iov_step_f` for kernel addresses and `iov_ustep_f` for user addresses. Per-type helpers include `iterate_ubuf()`, `iterate_iovec()`, `iterate_kvec()`, `iterate_bvec()`, `iterate_folioq()`, `iterate_xarray()`, and `iterate_discard()`. Public dispatch helpers are `iterate_and_advance2()`, `iterate_and_advance()`, and `iterate_and_advance_kernel()`.

## Control Flow
The dispatch helpers clamp requested length to `iter->count`, return zero for empty work, select the iterator kind, and call the appropriate per-type iterator. Each per-type helper computes a segment, calls the step function with base, progress, length, and private data, treats the callback return value as unconsumed bytes, advances offsets/segment pointers, reduces `iter->count`, and stops on partial consumption. Page-backed iterators map pages or folios locally for each segment and unmap immediately.

## Dependencies
The header includes UIO definitions, bio vector types, and folio queue definitions. It relies on iterator type predicates, page/folio mapping helpers, xarray iteration, RCU read locking, and page-size macros from included dependencies.

## Integration Points
Filesystem, block, networking, and memory code use `iov_iter` to process heterogeneous buffer sources uniformly. These helpers are a building block for copy/checksum/encryption style loops that need to advance iterator state as bytes are processed.

## Risks
User-buffer callbacks may fault because no pinning is performed. Kernel-only iteration explicitly does not handle UBUF or IOVEC. Step callbacks must return the unprocessed byte count correctly; otherwise iterator state can advance too far or stall. Page-backed helpers must preserve local map/unmap pairing and avoid sleeping in invalid contexts.

## Test/Build Signals
Tests should cover all iterator types, partial callback consumption, zero-length requests, count clamping, multi-segment advancement, folio queue extension, xarray holes/retry behavior, and discard iterators. Build signals include type-checking of both user and kernel step callbacks.
