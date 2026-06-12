# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/ctxt-info.c

## Purpose
This file implements legacy PCIe context-info allocation for firmware self-init and shared helpers for allocating firmware image sections into DMA memory. It prepares context descriptors, RX/TX queue addresses, control flags, firmware DRAM section addresses, firmware-load interrupts, and cleanup for older context-info devices.

## Important APIs/data structures
- `iwl_pcie_ctxt_info_dma_alloc_coherent()` allocates DMA memory while avoiding buffers that cross a 4 GiB boundary.
- `iwl_pcie_ctxt_info_alloc_dma()` allocates a DMA block and copies firmware section data into it.
- `iwl_pcie_init_fw_sec()` splits firmware sections into LMAC, UMAC, and paging groups and records DMA addresses in context DRAM fields.
- `iwl_pcie_ctxt_info_init()` allocates and initializes `struct iwl_context_info` and kicks firmware self-load by writing `CSR_CTXT_INFO_BA`.
- `iwl_pcie_ctxt_info_free_paging()` and `iwl_pcie_ctxt_info_free()` release paging, context-info, and firmware-section allocations.
- Key state is held in `trans->init_dram` and `struct iwl_trans_pcie`.

## Control flow
DMA allocation recurses up to a small depth if the allocated block crosses a 32-bit boundary, freeing unsuitable allocations after a replacement is found. Firmware section initialization counts sections until separator markers: LMAC sections first, UMAC sections after the CPU separator, and paging sections after the second separator. LMAC and UMAC sections are stored in `dram->fw`, while paging sections are stored separately in `dram->paging` because their lifetime extends until device shutdown rather than firmware ALIVE.

Legacy context initialization allocates `struct iwl_context_info`, fills version and MAC ID fields, derives RX buffer and completion-buffer size flags, records RX queue DMA addresses, points the host command queue at the command TXQ, calls `iwl_pcie_init_fw_sec()` to stage firmware sections, stores the context pointer in transport-private state, enables firmware-load interrupts, applies debug destination when enabled, and writes the context DMA address to the device CSR. Cleanup frees the context and calls the shared firmware-image cleanup helper.

## Dependencies
This file depends on PCIe transport-private state, firmware image section layout and separator constants, context-info firmware ABI structures, RX/TX queue allocation already having occurred, DMA coherent allocation, CSR register helpers, and inline helpers from `gen1_2/internal.h` such as `iwl_txq_crosses_4g_boundary()`, `iwl_pcie_get_num_sections()`, `iwl_pcie_ctxt_info_free_fw_img()`, `iwl_enable_fw_load_int_ctx_info()`, and `iwl_pcie_dbg_on()`.

## Integration points
The legacy transport firmware-start path calls `iwl_pcie_ctxt_info_init()` to stage firmware for self-init devices. The v2 context-info path reuses `iwl_pcie_init_fw_sec()` and `iwl_pcie_ctxt_info_alloc_dma()` for firmware-section staging. Firmware ALIVE and device shutdown paths call the free helpers to release memory with correct paging lifetime semantics.

## Risks
Partial allocation failures in `iwl_pcie_init_fw_sec()` return immediately and rely on later cleanup to avoid leaks; callers need to unwind correctly. The section-counting logic assumes firmware image separators are present and ordered. Command queue and RX queue DMA addresses must be initialized before context setup. The 4 GiB boundary workaround is critical for hardware DMA behavior, and changing allocation size/type can reintroduce boundary-crossing descriptors.

## Test/build signals
Build signals include successful PCIe transport compilation with legacy context-info ABI headers. Runtime signals include firmware-load interrupt enablement, context base CSR write, ALIVE notification after self-init, and no boundary-crossing allocation warnings. Regression tests should exercise firmware images with LMAC/UMAC/paging sections, allocation-failure unwind, paging release on shutdown, debug destination setup, and RX buffer size variants from 2K through 12K.
