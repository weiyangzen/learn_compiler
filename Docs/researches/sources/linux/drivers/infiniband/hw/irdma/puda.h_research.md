# Research: sources/linux/drivers/infiniband/hw/irdma/puda.h

## Purpose
`puda.h` declares the privileged UDA support layer used by the Intel RDMA driver for internal datagram queues. It defines the shared interface for ILQ and IEQ resources, their buffer objects, completion metadata, and helper entry points used by the C implementation and by adjacent connection-management code.

## Important APIs and Data Structures
The central types are `enum puda_rsrc_type`, `enum puda_rsrc_complete`, `struct irdma_puda_buf`, `struct irdma_puda_rsrc_info`, and `struct irdma_puda_rsrc`. `struct irdma_puda_buf` carries DMA-backed packet storage plus parsed header pointers, TCP sequence metadata, VLAN/source-MAC flags, AH id, loopback state, and a VSI backpointer. `struct irdma_puda_rsrc` owns the CQ, QP, PD, DMA memory, SQ/RQ tracking arrays, buffer pool, pending TX list, callbacks, and PUDA/IEQ statistics.

The exported functions split into buffer-pool operations (`irdma_puda_get_bufpool`, `irdma_puda_ret_bufpool`), send/poll/resource management (`irdma_puda_send`, `irdma_puda_send_buf`, `irdma_puda_create_rsrc`, `irdma_puda_dele_rsrc`, `irdma_puda_poll_cmpl`), and IEQ support (`irdma_ieq_get_qp`, `irdma_ieq_check_mpacrc`, `irdma_ieq_process_fpdus`, `irdma_ieq_cleanup_qp`, address-handle helpers).

## Control Flow
Callers populate `struct irdma_puda_rsrc_info` with queue sizes, IDs, buffer sizing, callbacks, and statistics instance information, then call `irdma_puda_create_rsrc`. Runtime completions arrive through `irdma_puda_poll_cmpl`, which dispatches receive buffers to `receive` and send completions to `xmit_complete`. IEQ-specific paths use the declared helpers to identify the target QP, validate MPA CRC, update TCP/IP header fields, create/free address handles, and process accumulated FPDUs.

## Dependencies
The header depends on core IRDMA software-context structures declared elsewhere: `struct irdma_sc_dev`, `struct irdma_sc_vsi`, `struct irdma_sc_qp`, `struct irdma_sc_cq`, `struct irdma_qp_uk`, `struct irdma_dma_mem`, `struct irdma_virt_mem`, `struct irdma_sc_pd`, `struct irdma_ah_info`, and `struct irdma_sc_ah`. It also uses Linux list, spinlock, refcount, Ethernet address, and fixed-width integer types via the surrounding driver headers.

## Integration Points
`puda.h` is the contract between the PUDA implementation in `puda.c`, hardware resource types from `type.h`, UDA address-handle support from `uda.h`, and higher-level CM/verbs code that supplies ILQ receive/transmit callbacks. It also exposes the IEQ cleanup and FPDU processing routines needed when QPs enter or leave exception mode.

## Risks
The structures expose low-level mutable state, including ring indices, DMA buffers, and list membership, so misuse can corrupt queue state or double-return buffers. The `list` field in `struct irdma_puda_buf` is documented as required to be first, which creates an ABI-like internal layout assumption. The resource-completion enum is used for unwind decisions, so adding states or changing transitions must preserve teardown safety.

## Test/Build Signals
Build coverage requires this header to compile with all dependent driver headers and with both Gen1 and newer hardware conditionals. Runtime validation should include ILQ/IEQ creation and deletion, RQ replenishment, send completion recycling, IEQ CRC/error paths, and reset teardown where hardware resources are skipped but DMA-backed allocations are still released.
