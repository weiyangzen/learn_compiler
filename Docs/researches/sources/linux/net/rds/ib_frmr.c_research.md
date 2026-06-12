# Research: sources/linux/net/rds/ib_frmr.c

## Purpose
Implements fast-registration memory region handling for RDS/IB. It allocates, maps, registers, invalidates, recycles, and frees FRMR-backed memory regions used for RDMA operations.

## Important APIs/Data Structures
- `struct rds_ib_mr` wraps a memory region, scatterlist mapping, pool pointer, owning connection, and FRMR state.
- `struct rds_ib_frmr` stores the IB MR, state, registration/invalidation flags, waitqueues, WR, page count, and byte length.
- `rds_ib_reg_frmr()` obtains an MR and registers a scatterlist, returning the remote key.
- `rds_ib_unreg_frmr()` invalidates a list of MRs, tears mappings down, and frees stale or goal-selected entries.
- `rds_ib_mr_cqe_handler()` handles registration/invalidation completions.
- `rds_ib_free_frmr_list()` returns an MR to the correct pool list.

## Control Flow
Registration first tries to reuse an MR from the selected 8K or 1M pool, otherwise allocates a new `ib_mr`. Mapping tears down previous state, maps the scatterlist for bidirectional DMA, validates page alignment and maximum page count, posts an `IB_WR_REG_MR`, waits for registration completion, and returns the MR rkey. Registration consumes a fast-reg work-request credit and marks the FRMR in use.

Invalidation posts an `IB_WR_LOCAL_INV` for in-use MRs, waits until completion changes state away from in-use, then teardown unmaps DMA and unpins pages. Completion handling transitions failed MRs to stale, wakes registration/invalidation waiters, and returns fast-reg work-request credits. Freeing queues MRs to free or drop lists and may schedule pool flushing when too many pinned pages or dirty items accumulate.

## Dependencies
Depends on IB MR verbs, DMA scatterlist mapping, RDS/IB MR pools and workqueue, RDS/IB connection fast-reg counters, RDS stats, and waitqueues.

## Integration Points
Called by MR pool helpers declared in `ib_mr.h` and by RDMA send paths that need remote keys. Completion handling is invoked from send CQ polling in `ib_cm.c`. Pool flush workers consume the free/drop/clean lists maintained here.

## Risks
State transitions rely on `cmpxchg()` and memory barriers before counter updates. Busy-waiting for fast-reg credits can spin under pressure. Registration and invalidation wait synchronously for completions, so lost completions or CQ shutdown ordering can hang. Alignment and page-count validation protect hardware from invalid MRs. Stale MRs must be dropped rather than reused.

## Test/Build Signals
Build requires FRWR-capable IB support. Runtime signals include 8K and 1M pool selection, MR reuse, scatterlist alignment rejection, registration rkey return, completion wakeups, invalidation before teardown, stale transition on failed completions, pool flush scheduling, and shutdown waiting for fast-reg in-use count to drain.
