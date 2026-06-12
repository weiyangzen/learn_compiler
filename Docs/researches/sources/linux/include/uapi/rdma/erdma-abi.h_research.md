# Research: sources/linux/include/uapi/rdma/erdma-abi.h

## Purpose
Defines Alibaba ERDMA provider ABI structures for ucontext, CQ, and QP creation.

## Important APIs/Data Structures
- `ERDMA_ABI_VERSION` is the provider ABI version.
- `struct erdma_ureq_create_cq`, `erdma_uresp_create_cq`, `erdma_ureq_create_qp`, `erdma_uresp_create_qp`, and `erdma_uresp_alloc_ctx` describe queue buffer addresses, IDs, mmap offsets, DB records, and context capabilities.

## Control Flow
- User space allocates context, creates CQs with queue-memory addresses, then creates QPs that bind send/receive queues to completion queues.
- Responses return hardware queue identifiers and mmap/doorbell metadata needed for userspace fast paths.

## Dependencies
- Includes `<linux/types.h>` and relies on core uverbs commands for object lifetimes.

## Integration Points
- Used by ERDMA rdma-core provider code and the kernel ERDMA driver.
- The header supplies provider data carried in generic uverbs create-context/CQ/QP operations.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Small provider ABI means every field is high impact; changing a queue offset or ID field can break all existing user-space providers.

## Test/Build Signals
- Build signal is matching provider/kernel definitions for `ERDMA_ABI_VERSION`.
- Runtime signals are successful context allocation, CQ/QP creation, and functional send/receive completion paths.

