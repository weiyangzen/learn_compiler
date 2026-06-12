# Research: sources/linux/arch/s390/kernel/diag/diag310.c

## Purpose
This file implements DIAG 0x310 access for memory-topology discovery and exposes it through ioctl helpers used by `/dev/diag`.

## Important APIs/data structures
The request/response encoding uses `union diag310_response`, `union diag310_req_subcode`, and `union diag310_req_size`. Important internal helpers are `diag310()`, `diag310_get_subcode_mask()`, `diag310_get_memtop_stride()`, `diag310_get_memtop_size()`, `diag310_store_topology_map()`, `diag310_check_features()`, `memtop_get_stride_len()`, and `memtop_get_page_count()`. The exported ioctl backends are `diag310_memtop_stride()`, `diag310_memtop_len()`, and `diag310_memtop_buf()`.

## Control flow
The exported entry points first call `diag310_check_features()`, which caches feature availability after consulting both SCLP capability state and DIAG subcode availability bits. Stride and page-count queries then fetch or reuse cached values. `diag310_memtop_buf()` reads a user-requested nesting level and destination address, allocates a vmalloc buffer sized from the cached page count, fills it with DIAG subcode 5, and copies the resulting topology map back to userspace.

## Dependencies
It depends on `asm/diag.h`, `asm/sclp.h`, the `uapi/asm/diag.h` request structures, user-copy helpers, and vmalloc. It also relies on the generic DIAG statistics path in `diag.c`.

## Integration points
Its direct integration point is the `/dev/diag` ioctl multiplexer, which forwards three DIAG310-related request codes into this file. It also depends on SCLP feature discovery to know whether the underlying hypervisor service exists.

## Risks
The file caches stride/page counts once discovered, so wrong caching or stale assumptions would persist for the lifetime of the system. Userspace addresses are passed back through ioctl structures, making copy size and level validation critical. The code also maps DIAG return codes onto Linux errno values, so incorrect mapping would mislead callers.

## Test/build signals
There are no dedicated tests. Runtime validation comes from `/dev/diag` users successfully querying stride, length, and topology buffers on machines advertising DIAG310 support.
