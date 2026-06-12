# Research: sources/linux/drivers/infiniband/sw/siw/siw_verbs.h

## Purpose
`siw_verbs.h` declares the SIW RDMA verbs callbacks implemented in `siw_verbs.c` and exposes the SGE copy helper used by posting paths. It is the interface between `siw_main.c` device operation registration and the concrete verbs implementation.

## Important APIs/Data Structures
- `siw_copy_sgl()` converts RDMA core `struct ib_sge` arrays into SIW ABI `struct siw_sge` arrays by copying address, length, and lkey.
- Context and query prototypes include `siw_alloc_ucontext()`, `siw_dealloc_ucontext()`, `siw_query_device()`, `siw_query_port()`, `siw_get_port_immutable()`, and `siw_query_gid()`.
- Object lifecycle prototypes cover PD, QP, CQ, MR, and SRQ creation/destruction/modification/query operations.
- Posting and polling prototypes include `siw_post_send()`, `siw_post_receive()`, `siw_post_srq_recv()`, `siw_poll_cq()`, and `siw_req_notify_cq()`.
- Memory registration prototypes include `siw_reg_user_mr()`, `siw_alloc_mr()`, `siw_get_dma_mr()`, `siw_map_mr_sg()`, and `siw_dereg_mr()`.
- Event and mmap prototypes expose SIW async event dispatch and user mmap cleanup.

## Control Flow
The header itself is declarative. `siw_main.c` assigns these functions into the RDMA core operation table, after which RDMA core calls them for user and kernel verbs operations. Posting paths use `siw_copy_sgl()` to normalize incoming RDMA SGLs before queue entries are made visible to QP TX/RX code.

## Dependencies
The file depends on Linux errno, IWCM, RDMA verbs and uverbs headers, plus `siw.h` and `siw_cm.h`. Function signatures must track RDMA core changes, especially uverbs attributes, `ib_udata`, and MR registration parameters.

## Integration Points
`siw_main.c` includes this header to populate `siw_device_ops`. `siw_qp.c` and `siw_cm.c` use the event and CM-related prototypes indirectly through shared includes. `siw_verbs.c` must keep definitions exactly aligned with these declarations.

## Risks
Declaration drift against `siw_verbs.c` or RDMA core APIs causes build breaks. Duplicated declarations, such as repeated `siw_query_port()`, are harmless to C but can obscure interface review. Any new verbs callback added to `siw_device_ops` should be declared here to keep the private interface coherent.

## Test/Build Signals
Build signals are the main validation: all declarations must match definitions and RDMA core callback types. Runtime signals are indirect through successful RDMA device registration and execution of verbs operations such as create QP/CQ, post send/recv, poll CQ, map MR, and dispatch events.
