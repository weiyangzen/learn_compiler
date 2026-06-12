# Research: sources/linux/include/uapi/rdma/cxgb4-abi.h

## Purpose
Defines Chelsio T4/T5/T6 iWARP provider uverbs ABI structures for context, PD, CQ, QP, and SRQ creation.

## Important APIs/Data Structures
- `C4IW_UVERBS_ABI_VERSION` version-tags the provider interface.
- `struct c4iw_create_cq`, `c4iw_create_cq_resp`, `c4iw_create_qp_resp`, `c4iw_create_srq_resp`, `c4iw_alloc_ucontext_resp`, and `c4iw_alloc_pd_resp` carry queue identifiers, sizes, status-page addresses, and doorbell/key data.
- Small enums describe CQ/QP/SRQ response memory-map keys and flags.

## Control Flow
- User space allocates a ucontext and PD, creates a CQ with user memory, then creates QPs/SRQs that return hardware identifiers and mmap keys.
- The provider response data tells rdma-core where to map queues and how to ring Chelsio-specific doorbells.

## Dependencies
- Includes `<linux/types.h>`; semantically extends the base uverbs command structures from `ib_user_verbs.h`.

## Integration Points
- Used by the cxgb4 rdma-core provider and the kernel `iw_cxgb4` driver.
- Tied to the RDMA CM/iWARP flow for connection management while this header covers the queue resource ABI.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Queue memory keys and status-page offsets are hardware-specific; mismatch between provider and kernel driver versions can break queue polling or posting.

## Test/Build Signals
- Build signal is successful provider compilation with `C4IW_UVERBS_ABI_VERSION`.
- Runtime signals are successful ucontext allocation, CQ/QP/SRQ creation, valid mmap keys, and working CQ polling/post-send loops.

