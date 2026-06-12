# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_verbs.c

## Purpose
`rxe_verbs.c` exposes RXE as an RDMA core device by implementing `ib_device_ops`. It handles device and port queries, user contexts, PDs, AHs, SRQs, QPs, CQs, posting send/receive WRs, MR registration, deregistration, sysfs attributes, and final RDMA device registration.

## Important APIs/Data Structures
- `rxe_dev_ops` is the RXE `ib_device_ops` table.
- `rxe_register_device()` initializes `struct ib_device`, attaches the netdevice, sets ops, and registers with RDMA core.
- Object verb handlers include `rxe_alloc_pd()`, `rxe_create_ah()`, `rxe_create_srq()`, `rxe_create_qp()`, `rxe_create_cq()`, and destroy/query/modify counterparts.
- Work posting helpers include `validate_send_wr()`, `init_send_wqe()`, `rxe_post_send()`, `post_one_recv()`, and `rxe_post_recv()`.
- MR handlers include DMA MR, user MR, ODP user MR, fast MR allocation, rereg, and dereg.

## Control Flow
RDMA core calls into `rxe_dev_ops`. Create paths validate udata and attributes, add objects to RXE pools, initialize object-specific state, and finalize pool publication. Posting sends validates QP state, either schedules a user QP task or copies kernel WRs into the SQ and schedules the send task. Receive posting fills RQ WQEs under producer locks. CQ polling consumes completion queue entries. Registration sets one Ethernet RoCE port and a sysfs parent attribute.

## Dependencies
This file depends on RDMA core verbs APIs, user-copy helpers, RXE queue/pool/QP/SRQ/CQ/MR/MW/mcast helpers, ODP support, netdevice port-state queries, and RXE hardware counters.

## Integration Points
It is the primary integration with RDMA core and userspace libibverbs. It delegates QP, SRQ, queue, MR, MW, multicast, CQ, ODP, and networking behavior to other RXE files. It also exposes uverbs command support and object sizes to RDMA core.

## Risks
User ABI handling is broad and sensitive: malformed udata, mmap metadata, old/new user AH behavior, and queue mmap lifetimes all need care. Posting must validate WRs before queue insertion. Destroy paths must reject objects still in use, such as CQs with attached work queues or MRs with bound MWs. Source contains duplicated lines in a few spots, which may be harmless but deserve review.

## Test/Build Signals
Tests should run RDMA-core create/modify/query/destroy cycles for all objects, post send/recv from user and kernel paths, poll and resize CQs, register normal and ODP MRs, exercise unsupported flags and malformed udata, and verify sysfs parent/device registration.
