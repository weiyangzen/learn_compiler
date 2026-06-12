# Research: sources/linux/include/uapi/rdma/vmw_pvrdma-abi.h

## Purpose
Defines VMware paravirtual RDMA provider ABI structures, work/completion opcodes, doorbell offsets, address vectors, WQEs, CQEs, and resource creation payloads.

## Important APIs/Data Structures
- `PVRDMA_UVERBS_ABI_VERSION` and UAR doorbell offset/bit macros define version and user access region layout.
- `enum pvrdma_wr_opcode`, `pvrdma_wc_status`, `pvrdma_wc_opcode`, `pvrdma_wc_flags`, and `pvrdma_network_type` define operation/status values.
- `struct pvrdma_alloc_ucontext_resp`, `pvrdma_alloc_pd_resp`, `pvrdma_create_cq/resp`, `pvrdma_resize_cq`, `pvrdma_create_srq/resp`, `pvrdma_create_qp/resp`, `pvrdma_av`, `pvrdma_sge`, `pvrdma_rq_wqe_hdr`, `pvrdma_sq_wqe_hdr`, and `pvrdma_cqe` define resource and queue layouts.

## Control Flow
- User space allocates context/PD, creates queues, maps a UAR, posts WQEs, rings QP/SRQ doorbells, arms/polls CQs through doorbell bits, and consumes CQEs.
- Atomic extended payload structures support compare-swap and fetch-add operations.

## Dependencies
- Includes `<linux/types.h>` and extends generic uverbs resource lifecycles.

## Integration Points
- Used by VMware PVRDMA guest providers and the kernel paravirtual RDMA driver.
- UAR doorbell macros define the guest/user interface to virtual RDMA device queues.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Doorbell bit definitions are part of the virtual hardware ABI and must match device emulation.
- Work request and completion opcode/status values need to stay aligned with generic RDMA semantics and PVRDMA device behavior.

## Test/Build Signals
- Build signal is PVRDMA provider/kernel compilation with ABI version 3.
- Runtime signals are successful queue creation, UAR mapping, send/recv/atomic posting, and CQE status decoding in a VM.

