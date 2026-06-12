# Research: sources/linux/drivers/infiniband/hw/ionic/ionic_admin.c

## Purpose

`ionic_admin.c` implements the Ionic RDMA admin/event queue infrastructure. It creates and destroys RDMA EQs, admin CQs, and admin queues; posts and completes admin work requests; handles admin timeouts and RDMA LIF reset/kill flows; dispatches CQ/QP async events; and flushes live QPs/CQs during fatal paths.

## Important APIs/Data Structures

- `ionic_evt_workq` is the shared workqueue used for admin CQ polling, EQ polling, delayed admin watchdog work, and reset work.
- `ionic_admin_post()` chooses an admin queue and queues an `ionic_admin_wr`.
- `ionic_admin_wait()` waits for command completion with busy-wait, interruptible, teardown, or normal uninterruptible semantics.
- `ionic_create_rdma_admin()` and `ionic_destroy_rdma_admin()` allocate and free EQ/admin-CQ/admin-Q arrays.
- `ionic_kill_rdma_admin()` transitions admin state through active, paused, and killed while resetting the RDMA LIF.
- `struct ionic_aq` holds queue state, lock, admin state, CQ pointer, queued/posting WR lists, per-WQE WR tracking, watchdog timestamp, and work item.
- `struct ionic_eq` holds event queue, interrupt vector/index, arming state, enable flag, and poll work.
- `ionic_rdma_queue_devcmd()` and `ionic_rdma_reset_devcmd()` issue base device commands through the underlying Ionic admin queue.

## Control Flow

Admin posting adds a WR to an AQ's pending list under lock and immediately polls if the queue was idle. `ionic_admin_poll_locked()` first completes or fails queued WRs if the admin state is killed, then consumes admin CQEs, validates CQE type/qid/index, completes matching WRs, consumes queue strides, rearms or rings CQ doorbells, and finally copies pending WR payloads into the admin queue while there is space. Posted commands are rung via the AQ doorbell.

Waiting either busy-polls with short delays, sleeps interruptibly with a one-second timeout, or waits uninterruptibly for commands that must be completed by reset/kill handling. Completion errors are converted to `-EINVAL`; killed admin state returns `-ENODEV` except on teardown paths.

The delayed watchdog work scans all AQs, tries to make progress by polling missed completions, reschedules while work remains, and calls `ionic_admin_timedout()` to queue reset work if a command exceeds the timeout. Reset work invokes `ionic_kill_rdma_admin()`, which pauses AQs, requests RDMA LIF reset, kills the IB device state, and dispatches a fatal RDMA event when requested.

EQ handling polls color-wrapped EQEs, dispatches CQ or QP events by xarray lookup with kref protection, and arms/unmasks interrupts when the budget is not exhausted. EQ creation allocates queue memory, an interrupt, IRQ handler, and a device RDMA EQ command.

Admin creation bounds requested EQ/AQ counts, creates enough EQs, creates one admin CQ per AQ, creates each AQ, connects CQ context to AQ, and marks admin state active. Destruction cancels watchdog/reset work, destroys AQs and their CQs, then destroys EQs.

## Dependencies

This file depends on Ionic firmware command definitions, Ionic queue helpers, interrupt helpers from the base Ionic driver, RDMA CQ/QP event callbacks, `ionic_create_cq_common()` / `ionic_destroy_cq_common()` from `ionic_controlpath.c`, xarrays for CQ/QP lookup, workqueues, completions, spinlocks, krefs, DMA barriers, and doorbell helpers.

## Integration Points

All control-path resource operations in `ionic_controlpath.c` post admin WRs through this file. CQ and QP async event handling calls into IB consumer callbacks. Fatal admin timeout/reset paths call `ionic_flush_qp()` and `ionic_notify_flush_cq()` from the control path. The underlying Ionic Ethernet/LIF layer supplies interrupts, devcmds, doorbell pages, and reset requests.

## Risks

- Admin queue state transitions are concurrency-sensitive; commands must not be posted to hardware while reset has paused or killed the queues.
- Busy-wait paths run with constraints suitable for create/destroy AH and can hold CPUs with IRQs disabled for bounded time.
- CQE validation must protect against stale, wrong-queue, or out-of-order completions.
- Timeout handling kills all admin queues if any one command stalls, which is correct for safety but broad in blast radius.
- Event dispatch relies on kref-protected xarray lookups; missing puts would leak resources, while missing gets would race destroy.
- The local source snapshot includes an apparent duplicated `if (rc)` in admin queue creation, which should be caught by compile review even if behavior is unchanged.

## Test/Build Signals

Build should cover workqueue, interrupt, and base Ionic devcmd integration. Runtime tests should create admin infrastructure with minimum and reduced EQ/AQ counts, post successful and failing admin commands, exercise busy-wait and teardown waits, trigger CQ/QP events, and inject admin CQ misses/timeouts to validate reset and fatal event paths. Clean unload should cancel all work and free all IRQs, queues, and admin CQs.
