# Research: sources/linux/include/uapi/rdma/mthca-abi.h

## Purpose
Defines Mellanox mthca provider ABI structures for older InfiniBand HCAs, covering ucontext, PD, MR registration, CQ/SRQ/QP creation, and CQ resize.

## Important APIs/Data Structures
- `MTHCA_UVERBS_ABI_VERSION` version-tags the provider ABI.
- `MTHCA_MR_DMASYNC` flags memory registration behavior.
- `struct mthca_alloc_ucontext_resp`, `mthca_alloc_pd_resp`, `mthca_reg_mr`, `mthca_create_cq/resp`, `mthca_resize_cq`, `mthca_create_srq/resp`, and `mthca_create_qp` carry provider data.

## Control Flow
- User space allocates context/PD, registers memory with mthca options, and creates queues by providing buffer and doorbell addresses.
- Responses return queue identifiers and mmap keys for user-mode access to device resources.

## Dependencies
- Includes `<linux/types.h>` and extends legacy uverbs commands.

## Integration Points
- Used by the mthca rdma-core provider and kernel driver for older Mellanox InfiniBand devices.
- The provider data fits into `driver_data` tails in `ib_user_verbs.h` command structures.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- Legacy hardware ABI must remain stable even if the provider is rarely changed.
- DMA sync behavior and queue buffer addresses affect memory coherency and data integrity.

## Test/Build Signals
- Build signal is provider/kernel compilation against ABI version 1.
- Runtime signals are successful context/MR/CQ/QP setup and completion handling on supported hardware or compatibility tests.

