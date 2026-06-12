# Research: sources/linux/drivers/gpu/drm/omapdrm/omap_dmm_priv.h

## Purpose
This private header defines DMM/TILER register offsets, IRQ/status bit masks, PAT descriptor layout, refill buffer sizing, platform data, and internal driver state used by `omap_dmm_tiler.c`.

## Important APIs/Data Structures
Important constants include `DMM_*` register offsets, `DMM_IRQSTAT_*` masks, `DMM_PATSTATUS_*` bits, `DMM_FIXED_RETRY_COUNT`, `DESCR_SIZE`, `REFILL_BUFFER_SIZE`, and `OMAP5_LUT_OFFSET`. Core structures are `struct pat_ctrl`, `struct pat`, `struct dmm_txn`, `struct refill_engine`, `struct dmm_platform_data`, and `struct dmm`.

## Control Flow
The header contains no executable flow, but its structs encode the refill flow: a transaction allocates PAT descriptors and data tables from an engine refill buffer; an engine tracks completion, async state, and idle-list membership; the top-level `dmm` owns MMIO, IRQ, dummy page, refill memory, TCM containers, allocation lists, platform flags, and optional errata workaround DMA state.

## Dependencies
It relies on types from Linux DMA, completion, list, atomic, page, spinlock, and TCM structures included by the implementation. It is private to the DMM/TILER implementation and should not be a public driver ABI.

## Integration Points
`omap_dmm_tiler.c` uses these definitions for every register access, IRQ decode, PAT refill descriptor, transaction commit, and DMM probe/remove operation. `omap_dmm_tiler.h` exposes only the higher-level public TILER API.

## Risks
Register offsets and bitfields are hardware ABI. `struct pat` fields are consumed by hardware, so packing/size/alignment assumptions matter. `REFILL_BUFFER_SIZE` is a fixed capacity for descriptor/data generation, and `alloc_dma()` asserts it is not exceeded. The comment intentionally excludes `DMM_PATSTATUS_ERR_ACCESS` from fatal errors.

## Test/Build Signals
Build signals are successful DMM/TILER compilation. Runtime signals include DMM probe reading hardware info, PAT refill transactions completing, IRQ status decoding correctly, debugfs tiler maps, and resume reinitializing LUT entries.
