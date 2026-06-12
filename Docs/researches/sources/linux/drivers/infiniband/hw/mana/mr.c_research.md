# Research: sources/linux/drivers/infiniband/hw/mana/mr.c

## Purpose
This file implements MANA memory registration, DMA MR, memory windows, device memory allocation, device-memory MR registration, and MR/MW/DM destruction.

## Important APIs/data structures
- `mana_ib_reg_user_mr()` registers regular userspace memory.
- `mana_ib_reg_user_mr_dmabuf()` registers pinned dma-buf memory.
- `mana_ib_get_dma_mr()` creates a GPA DMA MR.
- `mana_ib_alloc_mw()` and `mana_ib_dealloc_mw()` manage type 1/type 2 memory windows.
- `mana_ib_alloc_dm()`, `mana_ib_dealloc_dm()`, and `mana_ib_reg_dm_mr()` manage device memory and MRs over it.
- Internal helpers translate access flags and send GDMA create/destroy MR or DM commands.

## Control flow
User MR registration validates flags, pins memory, creates a GDMA DMA region with the requested IOVA, selects GVA or zero-based MR type, sends `GDMA_CREATE_MR`, and returns lkey/rkey. Dma-buf registration follows the same path using `ib_umem_dmabuf_get_pinned()`. DMA MR creation sends a GPA MR request without umem. Deregistration destroys the MR handle, releases any umem, and frees the wrapper. DM allocation sends `GDMA_ALLOC_DM`; DM MR registration sends a DM-type MR request with offset, length, and access flags.

## Dependencies
The file depends on GDMA MR/DM command structures, RDMA umem and dma-buf helpers, access flag definitions, DMA-region helpers from `main.c`, and provider wrappers from `mana_ib.h`.

## Integration points
`device.c` installs these functions in the base ops table and installs DM ops only for RNIC devices. `wr.c` uses lkeys from these registrations in posted SGEs, and AH send uses the PD local DMA lkey for AV DMA.

## Risks
Unsupported `ib_dmah` returns `-EOPNOTSUPP`. Access flag validation differs between normal MR invalid flags (`-EINVAL`) and dma-buf/DM unsupported flags (`-EOPNOTSUPP`). After successful MR create, the DMA-region handle is firmware-owned and intentionally not tracked locally; failure cleanup before that point must destroy the region.

## Test/build signals
Build requires GDMA MR type definitions and RDMA MR APIs. Runtime signals include valid lkey/rkey returns, successful deregistration, dma-buf registration only for pinned buffers, and no leaked DMA regions on create-MR failure.
