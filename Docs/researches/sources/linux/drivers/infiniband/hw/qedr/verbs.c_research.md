# Research: sources/linux/drivers/infiniband/hw/qedr/verbs.c

## Purpose
This file implements the QLogic qedr RDMA verbs provider. It is the driver-side execution layer behind the `ib_device_ops` registered elsewhere: device and port queries, user context setup, mmap, PD/XRCD allocation, CQ/SRQ/QP lifecycle, address handles, memory registration, send/receive posting, CQ polling, and MAD handling.

## Important APIs/Data Structures
The public APIs are the `qedr_*` verbs declared in `verbs.h`, including `qedr_create_qp`, `qedr_modify_qp`, `qedr_poll_cq`, `qedr_reg_user_mr`, and `qedr_create_cq`. Internally it operates on driver objects such as `qedr_dev`, `qedr_ucontext`, `qedr_pd`, `qedr_cq`, `qedr_qp`, `qedr_srq`, `qedr_mr`, `qedr_user_mmap_entry`, PBL tables, and QED firmware parameter structures.

## Control Flow
User context allocation asks firmware for a DPI, creates an RDMA mmap entry for the doorbell page, and returns doorbell/DPM limits to userspace. CQ, SRQ, QP, and MR creation validate user/kernel parameters, pin or allocate queues/PBLs, call `dev->ops->rdma_*` firmware hooks, register doorbell recovery records, and copy user responses. QP modification translates IB attributes and state into QED firmware parameters. Posting send/recv work requests fills WQE/RQE rings under `q_lock` and rings doorbells. CQ polling validates CQEs, maps requester/responder statuses into `ib_wc`, consumes chains, and doorbells the CQ consumer index.

## Dependencies
It depends on Linux DMA, networking, RDMA core, mmap helpers, `qedr.h`, QED RDMA HSI/ops, RoCE/iWARP connection manager helpers, GSI helpers, and userspace ABI definitions from `rdma/qedr-abi.h`.

## Integration Points
The file is called by RDMA core through qedr device ops and by upper RDMA consumers through ibverbs. It integrates with firmware through `dev->ops`, with doorbell recovery, xarrays for iWARP QP/SRQ lookup, GID/cache helpers, and userspace mappings through `rdma_user_mmap_entry_*`.

## Risks
The highest risks are queue/PBL cleanup on partial failures, QP state races with CQ flushing, user mmap lifetime, endianness in WQE/CQE fields, doorbell recovery consistency, and differences between RoCE and iWARP paths. CQ destroy waits for CNQ notifications but still depends on interrupt progress.

## Test/Build Signals
Build coverage comes from compiling the qedr driver with RDMA core, QED, RoCE, and iWARP enabled. Useful runtime signals are successful ibverbs resource creation, post-send/recv and CQ poll tests, MR registration/deregistration, mmap of doorbell pages, and firmware error paths for invalid QP transitions.
