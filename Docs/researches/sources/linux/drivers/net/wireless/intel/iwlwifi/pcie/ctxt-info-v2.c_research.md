# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/pcie/ctxt-info-v2.c

## Purpose
This file builds and manages PCIe context-info version 2 data used for firmware self-load on newer Intel devices. It allocates peripheral scratch, PRPH info, context info, firmware image sections, IML image memory, debug monitor configuration, and PNVM/reduced-power payload DRAM regions, then exposes helpers to kick firmware boot and publish payload addresses to scratch memory.

## Important APIs/data structures
- `iwl_pcie_ctxt_info_v2_alloc()` allocates and initializes the full v2 boot context.
- `iwl_pcie_ctxt_info_v2_kick()` writes context and IML DMA addresses to CSR registers and enables automatic firmware boot.
- `iwl_pcie_ctxt_info_v2_free()` releases IML, firmware image, context, scratch, and PRPH info allocations depending on firmware-alive state.
- `iwl_trans_pcie_ctx_info_v2_load_pnvm()` and `iwl_trans_pcie_ctx_info_v2_set_pnvm()` load and publish PNVM payloads.
- `iwl_trans_pcie_ctx_info_v2_load_reduce_power()` and `iwl_trans_pcie_ctx_info_v2_set_reduce_power()` do the same for reduced-power tables.
- Key structures include `struct iwl_context_info_v2`, `struct iwl_prph_scratch`, `struct iwl_prph_scratch_ctrl_cfg`, `struct iwl_prph_info`, `struct iwl_dram_regions`, and `struct iwl_dram_data`.

## Control flow
Allocation first derives scratch control flags from RX buffer size, URM/clock configuration, MTR format, IMR debug support, approved DMI systems needing SCU force active, and top-reset state. It allocates PRPH scratch, fills version/control/RBD/step-equalizer fields, enables early debug destination if configured, loads firmware sections into DRAM through shared context-info helpers, allocates a PRPH info page, and allocates the v2 context descriptor. It then connects context fields to PRPH scratch/info, RX status, command queue, RX used queue, MTR/MCR sizes, and finally copies the firmware IML image into DMA memory.

Kicking firmware enables the appropriate ALIVE or reset-done interrupt, writes context info, IML address, and IML size CSRs, then sets `CSR_AUTO_FUNC_BOOT_ENA`. Freeing always tears down IML and firmware-section DRAM, but leaves context/scratch/PRPH data in place when firmware is alive because later PNVM loading still uses those allocations.

PNVM and reduced-power loading are parallel flows. They no-op if already loaded or unsupported by device family, reject missing payloads or already-populated scratch fields, then either allocate a contiguous two-payload image or a segmented descriptor array plus per-chunk DMA regions depending on `IWL_UCODE_TLV_CAPA_FRAGMENTED_PNVM_IMG`. Setters write either descriptor-array base/aggregate size or contiguous base/size into PRPH scratch.

## Dependencies
This file depends on PCIe transport-private state from `gen1_2/internal.h`, firmware image section handling from `ctxt-info.c`, context-info v2 and PRPH scratch firmware ABI headers, CSR/PRPH register helpers, DMI matching, DMA coherent allocation, firmware debug/INI configuration, and PNVM capability bits. It also relies on transport RX/TX queues already being allocated so their DMA addresses can be embedded in the boot context.

## Integration points
The transport firmware-start path calls the allocation helper before firmware self-load and calls the kick helper to start IML-driven boot. Firmware ALIVE/failure paths call the free helper with different `alive` values to preserve or release scratch memory. PNVM and reduced-power loaders are used after firmware/ucode capability parsing to stage regulatory/platform payloads and then update PRPH scratch so firmware can consume them.

## Risks
The context contains many DMA addresses consumed directly by hardware and firmware; incorrect size, alignment, or lifetime can prevent boot or corrupt DMA. The free path intentionally preserves allocations when alive, so callers must pass the correct state to avoid breaking PNVM load or leaking memory after failed boot. Contiguous PNVM loading requires exactly two payload chunks and guards overflow; capability mismatches can reject valid payloads or present the wrong descriptor format. Debug destination setup depends on INI allocation state and may silently skip debug buffers if fragments are absent.

## Test/build signals
Build signals include successful compilation for gen1/2 PCIe transport with v2 context-info firmware ABI definitions. Runtime signals include IML DMA allocation, context CSR writes, ALIVE or reset-done interrupts after `iwl_pcie_ctxt_info_v2_kick()`, valid PNVM/reduced-power scratch fields, and no DMA allocation warnings. Regression scenarios should cover all supported RX buffer sizes, top reset, INI and legacy debug monitor destinations, fragmented and contiguous PNVM, reduced-power tables, failed allocation unwind, and alive-vs-not-alive free behavior.
