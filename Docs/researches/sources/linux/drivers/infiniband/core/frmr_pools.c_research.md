# Research: sources/linux/drivers/infiniband/core/frmr_pools.c

## Purpose

`frmr_pools.c` implements reusable Fast Registration Memory Region handle pools for RDMA devices. It groups FRMR handles by key properties, creates handles on demand, returns handles to per-key queues, maintains optional pinned handle targets, and ages idle handles through delayed work.

## Important APIs/Data Structures

- Public APIs are `ib_frmr_pools_init()`, `ib_frmr_pools_cleanup()`, `ib_frmr_pools_set_aging_period()`, `ib_frmr_pools_set_pinned()`, `ib_frmr_pool_pop()`, and `ib_frmr_pool_push()`.
- `struct ib_frmr_pools` owns an rbtree of pools, an `rb_lock`, provider `pool_ops`, a single-thread aging workqueue, and `aging_period_sec`.
- `struct ib_frmr_pool` stores the normalized `ib_frmr_key`, active and inactive `frmr_queue`s, a spinlock, delayed aging work, `in_use`, `max_in_use`, and `pinned_handles`.
- `struct frmr_queue` is a stack-like list of `frmr_handles_page` objects, each carrying an array of u32 handles.
- Provider integration is through `pool_ops->create_frmrs()`, `destroy_frmrs()`, and optional `build_key()`.

## Control Flow

Initialization allocates `struct ib_frmr_pools`, initializes the rbtree and lock, saves provider operations, creates the `frmr_aging_wq`, sets the default aging period to 60 seconds, and attaches the pools object to `device->frmr_pools`.

Pool lookup uses `ib_frmr_pool_find()` under a read lock. If no pool matches, `create_frmr_pool()` allocates and initializes a pool, then inserts it with `rb_find_add()` under the write lock. If another thread inserted an equivalent pool first, the new allocation is freed and the existing pool is returned.

`ib_frmr_pool_pop()` finds or creates a pool for `mr->frmr.key`, then `get_frmr_from_pool()` chooses a handle from the regular queue, the inactive queue, or a provider-created fresh handle. It increments `in_use`, updates `max_in_use`, and records the chosen pool and handle in the MR.

`ib_frmr_pool_push()` returns `mr->frmr.handle` to the regular queue, decrements `in_use`, and schedules aging when an empty queue becomes non-empty. Aging without pinned handles destroys all inactive handles, then moves the regular queue to inactive so handles survive one aging period before destruction. With pinned handles, `age_pinned_pool()` destroys only excess inactive handles and moves current regular handles to inactive, preserving the target total.

Cleanup assumes no concurrent FRMR operations and that all handles are returned. It walks the rbtree postorder, cancels each delayed work item, destroys handles in both queues, frees the pool, destroys the workqueue, and clears `device->frmr_pools`.

## Dependencies

The file depends on Linux rbtree, sort comparison helpers, spinlocks, workqueues, timers, list allocation, and RDMA verbs definitions. It includes the local `frmr_pools.h` for the pool structures and relies on external `rdma/frmr_pools.h` for key and provider operation declarations.

## Integration Points

- RDMA providers call `ib_frmr_pools_init()` with callbacks that know how to create and destroy device-specific FRMR handles.
- MR allocation or mapping code calls `ib_frmr_pool_pop()` to attach a handle to an MR and `ib_frmr_pool_push()` when the handle can be reused.
- Device or driver policy can call `ib_frmr_pools_set_pinned()` to pre-create or retain a target number of handles for a key.
- Aging policy is tunable per device through `ib_frmr_pools_set_aging_period()`.

## Risks

- Cleanup explicitly requires all handles to have been pushed back and no parallel FRMR operations; violating that can race pool destruction.
- `push_handle_to_queue_locked()` can fail allocating a new handles page; `ib_frmr_pools_set_pinned()` may have already created provider handles and only returns the push error, so callers need to treat partial failures carefully.
- `compare_keys()` intentionally treats a pool with less than double the requested `num_dma_blocks` as compatible when larger; this broad matching must remain aligned with provider expectations.
- Aging uses `GFP_ATOMIC` while holding spinlocks in some paths and may defer destruction if allocation fails.
- `ib_frmr_pool_push()` trusts `mr->frmr.pool`; callers must not push an MR that was not successfully popped.

## Test/Build Signals

- Build coverage should include the provider-facing `rdma/frmr_pools.h` declarations and the local private header.
- Functional tests should cover concurrent pool creation for the same key, pop from empty pools, push scheduling, aging movement from regular to inactive, pinned target growth/shrink, and cleanup after returned handles.
- Fault-injection signals include allocation failure for handle pages, handle arrays, and provider `create_frmrs()`.
