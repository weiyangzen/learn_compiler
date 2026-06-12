# Research: sources/linux/include/uapi/rdma/ocrdma-abi.h

## Purpose
Defines Emulex/OneConnect OCRDMA provider ABI structures for ucontext, PD, CQ, QP, and SRQ creation.

## Important APIs/Data Structures
- `OCRDMA_ABI_VERSION` and `OCRDMA_BE_ROCE_ABI_VERSION` identify provider and BE RoCE compatibility.
- `struct ocrdma_alloc_ucontext_resp`, `ocrdma_alloc_pd_ureq/uresp`, `ocrdma_create_cq_ureq/uresp`, `ocrdma_create_qp_ureq/uresp`, and `ocrdma_create_srq_uresp` are the main payloads.
- `MAX_CQ_PAGES`, `MAX_QP_PAGES`, and `MAX_UD_AV_PAGES` bound page-list arrays.

## Control Flow
- User space receives context capabilities, allocates PDs, creates CQs with page lists, and creates QPs/SRQs with provider buffer metadata.
- Page array limits constrain how user-space queues are described to the kernel.

## Dependencies
- Includes `<linux/types.h>` and is transported through generic uverbs commands.

## Integration Points
- Used by OCRDMA provider support and kernel driver code.
- PD/CQ/QP payloads plug into core verbs lifecycles while exposing hardware page mapping details.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Fixed page array limits must be enforced by user and kernel code.
- Dual ABI version constants imply compatibility with multiple hardware/firmware families.

## Test/Build Signals
- Build signal is matching OCRDMA provider and kernel structures.
- Runtime signals are successful resource creation and queue operation within fixed page limits.

