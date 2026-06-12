# Research: sources/linux/include/uapi/rdma/ionic-abi.h

## Purpose
Defines Pensando/AMD Ionic RDMA provider ABI structures for context allocation, AH, CQ, QP, and SRQ creation, plus doorbell and CMB capability flags.

## Important APIs/Data Structures
- `IONIC_ABI_VERSION` version-tags the provider ABI.
- `IONIC_EXPDB_*`, `IONIC_CMB_*`, and queue-type flags advertise expanded doorbell and controller-memory-buffer behavior.
- `struct ionic_ctx_req/resp`, `ionic_qdesc`, `ionic_ah_resp`, `ionic_cq_req/resp`, `ionic_qp_req/resp`, and `ionic_srq_req/resp` carry provider resource data.

## Control Flow
- User space requests a context with optional CMB/doorbell behavior, then creates CQ/QP/SRQ objects using queue descriptors and receives hardware IDs and mmap offsets.
- Queue descriptors unify address/length/key-style fields for the provider's rings.

## Dependencies
- Includes `<linux/types.h>` and relies on generic uverbs resource operations.

## Integration Points
- Used by the Ionic RDMA provider and kernel driver for provider-specific tails on uverbs commands.
- CMB and expanded doorbell flags integrate low-latency hardware mapping decisions into context and queue setup.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Doorbell width and CMB requirements must be negotiated accurately or user space may map unusable resources.
- Queue descriptor fields are provider-specific and need strict validation before kernel use.

## Test/Build Signals
- Build signal is matching provider/kernel definitions for `IONIC_ABI_VERSION`.
- Runtime signals are successful context allocation with expected capabilities and working queue creation/posting.

