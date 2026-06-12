# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_qp.c

## Purpose
This file implements PVRDMA queue pair lifecycle and data-path verbs: create, destroy, modify, query, post send, post receive, and reset cleanup.

## Important APIs/Data Structures
Public functions are `pvrdma_create_qp()`, `pvrdma_destroy_qp()`, `pvrdma_modify_qp()`, `pvrdma_query_qp()`, `pvrdma_post_send()`, and `pvrdma_post_recv()`. It uses `struct pvrdma_qp`, `pvrdma_wq` send/receive queues, ring states, CQ locks, SRQ pointers, page directories, and PVRDMA WQE headers/SGEs.

## Control Flow
Create validates QP type/flags/SRQ support, reserves a QP count, initializes locks/refcounts, maps user queue buffers or allocates kernel queue pages, posts `PVRDMA_CMD_CREATE_QP`, stores QPN/handle, inserts into `dev->qp_tbl`, and returns handles to userspace. Modify validates state transitions with RDMA core, copies attributes into a command, posts `MODIFY_QP`, and resets rings/CQEs if moving to RESET. Destroy sends `DESTROY_QP`, flushes CQEs, clears the table, waits for references, releases memory, and decrements counts. Post-send and post-recv validate state/SGEs/ring space, fill WQEs, advance producer tails with memory barriers, then ring the QP UAR doorbell.

## Dependencies
It depends on CQ flushing, page-directory helpers, ring helpers, MR fast-reg helpers, command ABI, RDMA core QP validation, and AH/MR conversion helpers.

## Integration Points
CQ polling uses QP handles to resolve completions. MR fast registration is encoded in RC send WQEs. Interrupt async events look up QPs from `dev->qp_tbl`.

## Risks
Kernel QPs need allocated ring-state pages; user QPs trust userspace ring buffers. Handle modulo indexing must align with table size. Post paths reject some opcode/type combinations but leave deeper validation to the device.

## Test/Build Signals
Signals include RC/UD/GSI QP creation, state transitions through INIT/RTR/RTS, send/recv posting, CQ completions, reset flushing, and clean teardown under active CQ polling.
