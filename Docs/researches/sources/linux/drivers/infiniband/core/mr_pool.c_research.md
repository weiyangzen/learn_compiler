# Research: sources/linux/drivers/infiniband/core/mr_pool.c

## Purpose
`mr_pool.c` provides a small exported helper layer for queue-pair-owned memory registration pools. It initializes a list with preallocated MRs, hands MRs out and back under the QP MR lock, and destroys remaining pool entries.

## Important APIs/Data Structures
- `ib_mr_pool_get(struct ib_qp *qp, struct list_head *list)` removes the first MR from a pool list, increments `qp->mrs_used`, and returns the MR or `NULL`.
- `ib_mr_pool_put(struct ib_qp *qp, struct list_head *list, struct ib_mr *mr)` adds an MR back to a pool list and decrements `qp->mrs_used`.
- `ib_mr_pool_init(struct ib_qp *qp, struct list_head *list, int nr, enum ib_mr_type type, u32 max_num_sg, u32 max_num_meta_sg)` allocates `nr` MRs into the list.
- `ib_mr_pool_destroy(struct ib_qp *qp, struct list_head *list)` removes and deregisters all MRs left on the list.
- Each MR is linked through `struct ib_mr::qp_entry`; synchronization uses `qp->mr_lock`.

## Control Flow
- Initialization loops `nr` times and allocates either `ib_alloc_mr_integrity()` for `IB_MR_TYPE_INTEGRITY` or `ib_alloc_mr()` for other types, adding each successful MR to the tail of the pool list.
- If allocation fails during initialization, the partially built pool is destroyed and the allocation error is returned.
- Get/put operations are lock-protected list operations paired with `qp->mrs_used` accounting.
- Destroy removes entries while holding the lock, drops the lock around `ib_dereg_mr()`, then reacquires it to continue draining.

## Dependencies
- Depends on RDMA verbs definitions from `<rdma/ib_verbs.h>` and public declarations from `<rdma/mr_pool.h>`.
- Uses core MR allocation/deregistration APIs and the QP's `pd`, `mr_lock`, and `mrs_used` fields.

## Integration Points
- Exported symbols are intended for RDMA transports or ULPs that want a reusable MR cache tied to a QP.
- Callers own the pool list head and decide how many MRs to preallocate, which MR type to use, and when to destroy the pool.
- The helper assumes all list entries are MRs linked by `qp_entry`.

## Risks
- `ib_mr_pool_destroy()` deregisters only MRs currently on the free list; callers must ensure checked-out MRs are returned or otherwise deregistered before destroy.
- `qp->mrs_used` accounting can underflow or become inaccurate if callers put an MR that was not obtained from the pool.
- Destroy deliberately drops the spinlock during deregistration; concurrent get/put must be externally excluded during teardown.

## Test/Build Signals
- Build signals are straightforward: any RDMA core build using `rdma/mr_pool.h` should link these exported symbols.
- Unit-style validation should cover successful init/destroy, partial allocation failure cleanup, get from empty pool, get/put accounting, and integrity MR allocation.
- Runtime leak checking should ensure all allocated MRs are deregistered on teardown.
