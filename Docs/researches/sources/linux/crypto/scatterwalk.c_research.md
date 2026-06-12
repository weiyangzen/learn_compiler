# Research: sources/linux/crypto/scatterwalk.c

## Purpose
Provides low-level helpers for moving through and copying between crypto scatterlists. These routines are utility infrastructure used throughout the crypto subsystem to skip offsets, copy to and from scatter walks, duplicate data between SG lists, and build forwarded SG views starting at a byte offset.

## Important APIs/data structures
Exported helpers include `scatterwalk_skip()`, `memcpy_from_scatterwalk()`, `memcpy_to_scatterwalk()`, `memcpy_from_sglist()`, `memcpy_to_sglist()`, `memcpy_sglist()`, and `scatterwalk_ffwd()`. They operate on `struct scatter_walk` and `struct scatterlist` and handle both normal and HIGHMEM-backed pages.

## Control flow
The simple helpers initialize or advance a scatter walk and then copy through repeated `scatterwalk_next()` slices. `memcpy_sglist()` is the most involved routine: it walks source and destination SGs in lockstep, calculates the maximal safe copy length for the current pages and offsets, performs page-aware copies with highmem mapping or direct linear addresses, flushes destination dcache when necessary, and advances into the next SG entry as offsets are exhausted. `scatterwalk_ffwd()` builds a tiny chained SG table that starts partway through an existing source list.

## Dependencies
Depends on the generic scatterlist and memory-mapping infrastructure plus the public crypto scatterwalk header. It is pure infrastructure and does not depend on any particular algorithm family.

## Integration points
Many files in this work item consume these helpers directly, including `krb5enc.c` for skipping associated data, `seqiv.c` for copying IV bytes in and out of packets, and `scompress.c` for pulling non-virtual source data into a scratch buffer. That makes this file a shared foundation beneath multiple crypto wrapper types.

## Risks
Scatterlist utilities are correctness-critical because they mediate between algorithm logic and actual memory. HIGHMEM page-boundary handling, overlapping-source assumptions, and dcache flush rules are the major subtle points. A bug here would manifest as data corruption in unrelated algorithms, making diagnosis difficult.

## Test/build signals
Build success is basic symbol export and compilation across HIGHMEM and non-HIGHMEM configurations. Runtime signals come indirectly from the many crypto algorithms that rely on these helpers; focused tests should exercise offset starts, multi-segment copies, same-memory no-op cases, and highmem-backed scatterlists.
