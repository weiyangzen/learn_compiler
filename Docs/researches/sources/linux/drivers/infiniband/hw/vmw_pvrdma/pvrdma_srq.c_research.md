# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_srq.c

## Purpose
This file implements PVRDMA shared receive queue verbs for user clients: create, query, modify limit, destroy, and resource cleanup.

## Important APIs/Data Structures
Public APIs are `pvrdma_create_srq()`, `pvrdma_destroy_srq()`, `pvrdma_modify_srq()`, and `pvrdma_query_srq()`. It uses `struct pvrdma_srq` fields for user memory, page directory, ring state, SRQ handle, locks, refcount, and completion. Command structs are `pvrdma_cmd_create_srq`, `modify_srq`, `query_srq`, and `destroy_srq`.

## Control Flow
Create rejects kernel clients and non-basic SRQs, validates requested WR/SGE limits against device caps, reserves an SRQ count, copies userspace buffer information, pins umem, builds a page directory from umem DMA blocks, posts `PVRDMA_CMD_CREATE_SRQ`, stores the returned handle in `dev->srq_tbl`, and returns the SRQN. Query posts `QUERY_SRQ` and copies attributes back. Modify supports only `IB_SRQ_LIMIT`. Destroy posts `DESTROY_SRQ`, clears the table, waits for references, releases umem/page directory, and decrements the count.

## Dependencies
It depends on RDMA udata/umem helpers, page-directory utilities, command posting, PD handles, SRQ capability fields, and the SRQ object table created in `pvrdma_main.c`.

## Integration Points
QP creation may attach to SRQs by handle. Async event handling looks up SRQs in `dev->srq_tbl` to deliver SRQ events.

## Risks
Kernel SRQs are not supported, so kernel consumers must avoid this path. Table indexing uses handle modulo on insert but direct handle on cleanup, requiring device handle range consistency. Failed copy-back destroys the just-created SRQ.

## Test/Build Signals
Signals include user SRQ create/query/modify/destroy operations, QP creation with SRQ, SRQ limit events, and expected `-EOPNOTSUPP` for kernel or non-basic SRQs.
