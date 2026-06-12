# Research: sources/linux/include/rdma/rdmavt_mr.h

## Purpose
This header defines rdmavt memory region and scatter/gather state internals used to validate keys, map segments, track references, and advance copy progress through SGEs.

## Important APIs/Data Structures
Key structures are `rvt_seg`, `rvt_segarray`, `rvt_mregion`, `rvt_lkey_table`, `rvt_sge`, and `rvt_sge_state`. Constants include `RVT_SEGSZ` and `RVT_MAX_LKEY_TABLE_BITS`. Inline helpers manage MR references (`rvt_get_mr`, `rvt_put_mr`), release SGE state (`rvt_put_ss`), compute copy length (`rvt_get_sge_length`), advance or skip SGEs (`rvt_update_sge`, `rvt_skip_sge`), and query key presence (`rvt_ss_has_lkey`, `rvt_mr_has_lkey`).

## Control Flow
RDMA operations validate an lkey/rkey into `rvt_mregion`/`rvt_sge` state, hold references while data is consumed, then advance through segment arrays as bytes are copied or skipped. When an SGE is exhausted, the helper releases the MR if requested and loads the next SGE.

## Dependencies
It depends on Linux per-cpu refcounts, completions, RCU pointers, spinlocks, page size constants, and generic `ib_pd`/`ib_sge` types from surrounding RDMA code.

## Integration Points
`rdma_vt.h` includes this header and exposes rdmavt key validation APIs. rdmavt send/receive/data-copy paths use SGE state to walk registered memory during packet processing.

## Risks
Reference handling is critical: failing to put MRs leaks memory regions, while early release can use freed mappings. Segment advancement must honor `mapsz`, `RVT_SEGSZ`, and zero-length cases. Lkey invalidation and RCU table lookups require correct synchronization with in-flight operations.

## Test/Build Signals
Signals include rdmavt MR registration/invalidation tests, lkey/rkey validation, SGEs spanning multiple segment arrays, zero-based and non-zero offsets, `rvt_skip_sge` boundary cases, refcount completion on MR teardown, and data-transfer stress over fragmented memory.
