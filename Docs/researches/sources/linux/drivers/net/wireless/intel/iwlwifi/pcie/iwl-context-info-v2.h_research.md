# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/iwl-context-info-v2.h

## Purpose
This header defines the second-generation PCIe context-info and peripheral-scratch ABI used to boot newer iwlwifi devices. It describes CSR offsets, scratch flags, firmware DRAM maps, PNVM/reduce-power configuration, message ring layout, and the transport APIs that allocate, kick, populate, and free the v2 context.

## Important APIs/data structures
Important constants include `CSR_CTXT_INFO_BOOT_CTRL`, `CSR_CTXT_INFO_ADDR`, `CSR_IML_DATA_ADDR`, `CSR_IML_SIZE_ADDR`, `CSR_IML_RESP_ADDR`, `CSR_AUTO_FUNC_BOOT_ENA`, `CSR_AUTO_FUNC_INIT`, and `UNFRAGMENTED_PNVM_PAYLOADS_NUMBER`.

The main ABI structures are `struct iwl_prph_scratch_version`, `struct iwl_prph_scratch_control`, `struct iwl_prph_scratch_pnvm_cfg`, `struct iwl_prph_scratch_mem_desc_addr_array`, `struct iwl_prph_scratch_hwm_cfg`, `struct iwl_prph_scratch_rbd_cfg`, `struct iwl_prph_scratch_uefi_cfg`, `struct iwl_prph_scratch_step_cfg`, `struct iwl_prph_scratch_ctrl_cfg`, `struct iwl_context_info_dram_fseq`, `struct iwl_prph_scratch`, `struct iwl_prph_info`, and `struct iwl_context_info_v2`. Public functions are `iwl_pcie_ctxt_info_v2_alloc()`, `iwl_pcie_ctxt_info_v2_kick()`, `iwl_pcie_ctxt_info_v2_free()`, `iwl_trans_pcie_ctx_info_v2_load_pnvm()`, `iwl_trans_pcie_ctx_info_v2_set_pnvm()`, `iwl_trans_pcie_ctx_info_v2_load_reduce_power()`, and `iwl_trans_pcie_ctx_info_v2_set_reduce_power()`.

## Control flow
The implementation that includes this header allocates a v2 context, fills message ring and scratch addresses, maps firmware image sections into DRAM descriptor arrays, writes PNVM or reduce-power payload metadata when present, writes the context-info address to device CSRs, and kicks auto-function boot. After firmware boot or reset, the corresponding free function tears down coherent allocations, with an `alive` argument indicating whether firmware-side resources may still be active.

## Dependencies
This header includes `iwl-context-info.h` for shared DRAM map definitions and uses iwlwifi firmware data types such as `struct iwl_trans`, `struct iwl_fw`, `struct fw_img`, `struct iwl_pnvm_image`, and `struct iwl_ucode_capabilities`. All wire structures use little-endian fixed-width fields and `__packed` layout because firmware consumes them directly.

## Integration points
The v2 context is integrated with PCIe boot code, PNVM loading, reduce-power table loading, message transfer/completion rings, and peripheral scratch polling. It is selected by newer device families that boot through IPC context info rather than the older single context-info table.

## Risks
Layout drift is the major risk: field order, size units, endianness, and `__packed` annotations are part of the firmware ABI. Scratch flags combine legacy and extended behavior, so setting an incompatible RB size, MTR format, debug destination, URM mode, or FSEQ flag can prevent boot or silently misconfigure firmware. The PNVM descriptor count is small for unfragmented payloads, so payload splitting assumptions must match firmware.

## Test/build signals
Build signals are compile coverage of PCIe context-info v2 code and any static assertions in implementation files. Runtime signals include successful firmware boot, valid peripheral info updates, PNVM/reduce-power loading logs, absence of context-info timeout errors, and correct behavior on firmware restart/free paths.
