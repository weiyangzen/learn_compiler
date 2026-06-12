# Research: sources/linux/drivers/infiniband/hw/qedr/verbs.h

## Purpose
This header exposes the qedr verbs implementation to the rest of the qedr driver. It is the declaration boundary between driver registration code and the implementation in `verbs.c`.

## Important APIs/Data Structures
The file declares query APIs (`qedr_query_device`, `qedr_query_port`, `qedr_iw_query_gid`, `qedr_query_pkey`), user context and mmap APIs, PD/XRCD/CQ/QP/SRQ/AH lifecycle APIs, MR registration and fast-registration APIs, send/recv posting APIs, CQ polling, MAD processing, and immutable port reporting.

## Control Flow
There is no executable control flow in the header. Its declarations define which functions can be bound into `ib_device_ops` and called by related qedr modules.

## Dependencies
The prototypes depend on RDMA core types such as `ib_device`, `ib_ucontext`, `ib_udata`, `ib_pd`, `ib_cq`, `ib_qp`, `ib_srq`, `ib_mr`, `ib_wc`, `ib_send_wr`, `ib_recv_wr`, `ib_port_immutable`, and kernel VM/scatterlist types.

## Integration Points
The header integrates `verbs.c` with qedr device registration, CM code, and any module that needs direct access to qedr verbs helpers. It also fixes the public signature expected by the RDMA core for operations such as `create_cq`, `reg_user_mr`, and `process_mad`.

## Risks
Prototype drift is the main risk: RDMA core callback signatures change over kernel versions, and any mismatch between this header, `verbs.c`, and the ops table will break builds. The user ABI-sensitive functions also need signatures that match current uverbs expectations.

## Test/Build Signals
The primary signal is successful compilation of qedr with this header included by the device registration code and `verbs.c`. Warnings about incompatible function pointer types would indicate stale declarations.
