# Research: sources/linux/drivers/infiniband/core/cq.c

## Purpose

`cq.c` implements kernel RDMA completion queue allocation, polling, completion dispatch, adaptive interrupt moderation, and shared CQ pooling. It gives kernel ULPs a CQ abstraction where work completions call `wr_cqe->done` from direct, softirq, or workqueue polling contexts.

## Important APIs/Data Structures

- `ib_process_cq_direct` polls and processes a CQ synchronously in caller context.
- `__ib_alloc_cq` allocates a kernel CQ with a selected polling context and sets up completion handlers, polling storage, restrack, notification, and optional DIM.
- `__ib_alloc_cq_any` chooses a completion vector in round-robin fashion and delegates to `__ib_alloc_cq`.
- `ib_free_cq` tears down polling, DIM, driver CQ resources, restrack, and software storage.
- `ib_cq_pool_get` obtains a shared CQ with enough unused CQEs and a matching completion vector, allocating a pool batch when needed.
- `ib_cq_pool_put` returns CQE capacity to a shared CQ.
- `ib_cq_pool_cleanup` frees all shared CQs for a device.
- `rdma_dim_prof`, `rdma_dim_init`, `rdma_dim_destroy`, and `ib_cq_rdma_dim_work` implement adaptive CQ moderation through DIM profiles.

## Control Flow

Completion processing is centralized in `__ib_process_cq`, which repeatedly calls `ib_poll_cq` through `__poll_cq`, iterates returned work completions, and invokes each `wc->wr_cqe->done(cq, wc)` callback. Processing stops when a poll returns less than a batch, the budget is reached, or no more completions are available.

Direct polling simply calls `__ib_process_cq` with a small stack batch. Softirq polling schedules an `irq_poll`; `ib_poll_handler` processes completions, completes the irq poll when under budget, arms CQ notifications with `IB_CQ_NEXT_COMP | IB_CQ_REPORT_MISSED_EVENTS`, and reschedules if events were missed. Workqueue polling follows the same pattern but uses a work item and a larger budget.

Allocation creates the driver CQ, allocates a work-completion array, sets restrack metadata, initializes DIM when supported, selects the completion handler based on `poll_ctx`, arms initial notifications for asynchronous contexts, and adds the resource to restrack. Freeing checks use counts and pooled CQE use, disables/cancels polling, destroys DIM, invokes driver pre/post destroy hooks as available, deletes restrack, and frees memory.

Shared CQ pooling uses per-device lists keyed by polling context. `ib_cq_pool_get` projects a CPU/vector hint into the available completion vector range, searches for a matching CQ with enough unused capacity, reserves CQEs under `cq_pools_lock`, and allocates a new batch of shared CQs when no match exists.

## Dependencies

- Driver CQ operations: `create_cq`, `destroy_cq`, optional `pre_destroy_cq`, optional `post_destroy_cq`, and optional `modify_cq`.
- RDMA core public verbs types including `ib_cq`, `ib_wc`, `ib_cqe`, `ib_cq_init_attr`, `ib_poll_context`, and completion vectors.
- Kernel workqueues, irq_poll, atomics, spinlocks, online CPU count, and allocation helpers.
- RDMA restrack for CQ tracking and trace events from `<trace/events/rdma_core.h>`.
- DIM infrastructure through `struct dim` and `rdma_dim`.

## Integration Points

- Kernel ULPs allocate CQs through exported allocation helpers and provide `wr_cqe->done` callbacks on work requests.
- Device code supplies CQ driver operations and per-device shared CQ pool lists/locks.
- Global completion workqueues `ib_comp_wq` and `ib_comp_unbound_wq` are used for workqueue polling contexts.
- Tracepoints record CQ allocation, free, poll, process, schedule, reschedule, and moderation changes.
- Device teardown invokes `ib_cq_pool_cleanup` to release shared CQs.

## Risks

- `IB_POLL_DIRECT` CQs must not receive unsolicited completions; the direct completion handler warns if that happens.
- Passing an unbounded direct budget can monopolize CPU if a CQ has many completions.
- `wr_cqe` must be populated by ULPs using this abstraction; successful completions without `wr_cqe` trigger warnings.
- Notification arming and missed-event handling are race-sensitive; incorrect ordering can lose completions or spin rescheduling.
- Shared CQ accounting relies on callers returning the same `nr_cqe` they reserved.
- DIM work must be canceled before freeing the CQ to avoid use-after-free.

## Test/Build Signals

- Build validates driver op signatures, poll context enum coverage, tracepoint references, DIM fields, and restrack integration.
- Runtime validation should allocate/free CQs in direct, softirq, bound workqueue, and unbound workqueue contexts; post completions and verify `done` callbacks; exercise missed event rescheduling; and clean up with nonzero use counts to confirm warnings.
- Shared-pool tests should request and return CQEs across multiple vectors and contexts, force pool expansion, and run device cleanup with all pool entries idle.
