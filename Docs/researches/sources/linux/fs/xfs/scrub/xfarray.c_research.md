# Research: sources/linux/fs/xfs/scrub/xfarray.c

## Purpose
This file implements `xfarray`, an xfile-backed array of fixed-size records for online scrub and repair. It stores large temporary record sets in shmem-backed xfiles so memory can be reclaimed, supports sparse unset slots, iteration over non-null records, and an optimized sort engine.

## Important APIs/data structures
Public APIs include `xfarray_create`, `xfarray_destroy`, `xfarray_load`, `xfarray_unset`, `xfarray_store`, `xfarray_store_anywhere`, `xfarray_element_is_null`, `xfarray_length`, `xfarray_load_next`, `xfarray_sort`, `xfarray_bytes`, and `xfarray_truncate`. Internal helpers convert between array indexes and xfile offsets. Sorting uses `struct xfarray_sortinfo` from `xfarray.h`, a caller-supplied `xfarray_cmp_fn`, cached folios, scratch records, and quicksort partition stacks.

## Control flow
Creation opens an xfile, allocates `struct xfarray` plus scratch space, records object size and max capacity, and optionally enforces required capacity. Stores write nonzero records and extend `nr`; unset either shrinks the tail or writes a zero record and increments `unset_slots`. Iteration uses `xfile_seek_data` to skip holes, loads records, and skips all-zero entries. Sorting chooses folio-local heapsort when possible, small-range scratch heapsort for short partitions, otherwise median-of-nine quicksort with an explicit stack and cached folio scanning.

## Dependencies
The file depends on `xfile` load/store/seek/folio/discard APIs, kernel `sort`, page/folio helpers, `XCHK_GFP_FLAGS`, `xchk_maybe_relax`, and tracepoints from `trace.h`.

## Integration points
Scrub and repair modules can use xfarray to collect and sort temporary metadata records without pinning large kernel allocations. `xfblob.c` uses the same xfile layer for variable-sized blobs, and `trace.h` provides xfarray diagnostic events.

## Risks
All-zero records are semantically unset, so callers must not store meaningful zero records. Concurrency control is caller-owned. Sort has explicit limits (`QSORT_MAX_RECS`) and must release cached folios on all exits. The `XFARRAY_SORT_KILLABLE` flag handling affects interruption behavior and should be verified against caller expectations.

## Test/build signals
Tests should cover power-of-two and non-power-of-two record sizes, sparse holes, `store_anywhere`, load-next iteration, truncation, capacity overflow, fatal-signal sort termination, and sort correctness across small, folio-contained, and large datasets. Tracepoints expose creation and sort statistics.
