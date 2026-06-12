# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_cq.c

## Purpose
This file implements PVRDMA completion queue verbs: create, destroy, poll, notification arming, and kernel CQE flushing during QP reset/destroy.

## Important APIs/Data Structures
Public functions are `pvrdma_create_cq()`, `pvrdma_destroy_cq()`, `pvrdma_poll_cq()`, `pvrdma_req_notify_cq()`, and `_pvrdma_flush_cqe()`. It uses `struct pvrdma_cq` fields for page directory, user memory, ring state, CQ handle, spinlock, refcount, and completion. CQEs are `struct pvrdma_cqe` from the PVRDMA ABI.

## Control Flow
Create validates flags and size, reserves a CQ count, maps user memory or allocates kernel pages with an extra ring-state page, initializes a page directory, sends `PVRDMA_CMD_CREATE_CQ`, stores the CQ in `dev->cq_tbl`, and returns the CQN to userspace. Notify writes an armed CQ doorbell and optionally reports missed data. Poll checks ring data, asks the device to poll if empty once, reads a CQE, maps status/opcode/flags to IB WC fields, and advances the consumer head. Destroy sends `PVRDMA_CMD_DESTROY_CQ`, clears the table entry, waits out references, releases memory, and decrements counts.

## Dependencies
It depends on page-directory helpers, command posting, ring helpers, UAR doorbells, RDMA udata helpers, and object tables initialized by `pvrdma_main.c`.

## Integration Points
QP destroy/reset calls `_pvrdma_flush_cqe()`. Interrupt completion handling in `pvrdma_main.c` uses CQ handles to call registered comp handlers. RDMA core invokes these through `ib_device_ops`.

## Risks
User CQs rely on userspace-provided buffers and ring state. Table clearing uses handles, while insertion uses modulo; handle range assumptions must match device capabilities. Poll returns only counts, so internal invalid-ring errors are hidden from callers.

## Test/Build Signals
Signals include successful user and kernel CQ creation, CQ notification interrupts, `ib_poll_cq()` returning expected WCs, and clean teardown with no stuck `refcnt` wait.
