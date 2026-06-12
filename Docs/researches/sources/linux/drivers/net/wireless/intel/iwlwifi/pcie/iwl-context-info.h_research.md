# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/iwl-context-info.h

## Purpose
This header defines the original PCIe context-info firmware boot ABI for iwlwifi devices. It describes the memory layout that the driver places in host DRAM so firmware can find RX buffer rings, the host command queue, debug/core-dump buffers, PNVM data, and firmware image sections.

## Important APIs/data structures
Important constants are `IWL_MAX_DRAM_ENTRY` and `CSR_CTXT_INFO_BA`. `enum iwl_context_info_flags` defines boot/control bits for auto-function init, early debug, core dump, RBD cyclic-buffer size, long TFD format, and RX buffer size encoding.

The ABI structures are `struct iwl_context_info_version`, `struct iwl_context_info_control`, `struct iwl_context_info_dram_nonfseq`, `struct iwl_context_info_rbd_cfg`, `struct iwl_context_info_hcmd_cfg`, `struct iwl_context_info_dump_cfg`, `struct iwl_context_info_pnvm_cfg`, `struct iwl_context_info_early_dbg_cfg`, and top-level `struct iwl_context_info`. Public helper declarations include `iwl_pcie_ctxt_info_init()`, `iwl_pcie_ctxt_info_free()`, `iwl_pcie_ctxt_info_free_paging()`, `iwl_pcie_init_fw_sec()`, `iwl_pcie_ctxt_info_dma_alloc_coherent()`, and `iwl_pcie_ctxt_info_alloc_dma()`.

## Control flow
The context-info implementation allocates coherent memory, copies firmware sections into DRAM chunks, populates UMAC/LMAC/paged image address arrays, configures default RX and command queue addresses, optionally provides debug and PNVM regions, writes control flags, and exposes the base address to device boot logic. Free paths release the table and section/paging allocations after shutdown or restart.

## Dependencies
The header depends on firmware image types (`struct fw_img`), transport state (`struct iwl_trans`), and DRAM bookkeeping (`struct iwl_dram_data`). It uses fixed little-endian fields and packed layout because the device firmware reads the structure directly.

## Integration points
This context table is consumed by PCIe boot code and firmware loader code. RX initialization provides RBD addresses, TX initialization provides the command queue address and size, debug code supplies core-dump/early-debug buffers, and PNVM loading can fill the platform NVM section.

## Risks
All fields are firmware ABI. Incorrect units, missing DMA alignment, wrong RX buffer-size flags, or stale DRAM pointers can break firmware boot. `IWL_MAX_DRAM_ENTRY` caps each firmware image map, so image-section splitting must not exceed firmware limits. Freeing paging or coherent buffers too early can leave firmware with dangling DMA addresses.

## Test/build signals
Build coverage comes from PCIe firmware loading paths that include this header. Runtime signals include firmware init completion, lack of context-info boot errors, successful host-command queue operation after boot, PNVM/debug buffer logs, and clean restart/free behavior.
