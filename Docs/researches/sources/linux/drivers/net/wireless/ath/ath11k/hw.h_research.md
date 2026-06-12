# Research: sources/linux/drivers/net/wireless/ath/ath11k/hw.h

## Purpose

`hw.h` defines the public hardware-abstraction contract used by the ath11k driver. It centralizes target resource sizing constants, firmware and board-data filenames, rate-code enums, bus identifiers, interrupt ring-mask layout, hardware parameter structures, hardware operation callbacks, firmware board-data IE types, register-offset structure layout, and extern declarations for chip-specific tables implemented in `hw.c` and related ath11k code.

## Important APIs and Data Structures

- Target resource macros such as `TARGET_NUM_VDEVS(ab)`, `TARGET_NUM_PEERS_PDEV(ab)`, `TARGET_NUM_PEERS_SINGLE(ab)`, `TARGET_NUM_PEERS_DBS(ab)`, `TARGET_NUM_PEERS_DBS_SBS(ab)`, `TARGET_NUM_STATIONS(ab)`, `TARGET_NUM_TIDS(ab, x)`, and fixed constants like `TARGET_AST_SKID_LIMIT`, `TARGET_NUM_PEER_KEYS`, `TARGET_NUM_MSDU_DESC`, and `TARGET_MAX_BCN_OFFLD` define firmware sizing inputs consumed by WMI configuration.
- Firmware and board-data constants include `ATH11K_FW_DIR`, `ATH11K_BOARD_MAGIC`, `ATH11K_BOARD_API2_FILE`, `ATH11K_DEFAULT_BOARD_FILE`, `ATH11K_DEFAULT_CAL_FILE`, `ATH11K_AMSS_FILE`, `ATH11K_M3_FILE`, and `ATH11K_REGDB_FILE_NAME`.
- `enum ath11k_hw_rate_cck` and `enum ath11k_hw_rate_ofdm` encode legacy CCK and OFDM hardware rate-code indexes. `ATH11k_HW_RATECODE_CCK_SHORT_PREAM_MASK` marks the CCK short-preamble bit.
- `enum ath11k_bus` distinguishes AHB and PCI integration.
- `struct ath11k_hw_ring_mask` stores per-external-IRQ-group masks for TX, RX monitor status, RX, RX error, RX WBM release, REO status, RXDMA-to-host, and host-to-RXDMA rings. The array length is fixed by `ATH11K_EXT_IRQ_GRP_NUM_MAX`.
- `struct ath11k_hw_tcl2wbm_rbm_map` maps a TCL ring number to a WBM ring number and return-buffer-manager ID. `struct ath11k_hw_hal_params` groups that map with the RX buffer return manager and number of TX rings.
- `struct ath11k_hw_params` is the broad per-device hardware descriptor. It contains identity fields, firmware layout, ops pointer, ring masks, register table, QMI service instance ID, CE configuration pointers, service map pointers, CE interrupt/remap data, datapath feature flags, spectral settings, interface support, power-save support, calibration behavior, firmware memory mode, vdev/peer sizing, suspend/regdb/L1SS/credit-flow support, HAL descriptor size, WMI diagnostics, reset behavior, SAR capability pointer, firmware file support, memory-region assumptions, off-channel TX support, multi-BSSID support, SRAM dump range, TCL retry/ring sizing, SMP2P WOW exit, firmware MAC sequencing, dual-station support, pdev suspend, and CFR sizing.
- `struct ath11k_hw_ops` is the central callback table. It covers pdev/mac/SRNG mapping, WMI config initialization, TX mesh enablement, RX descriptor field access, descriptor mutation/copy helpers, REO setup, MPDU peer-id extraction, address-2 access, and TX ring selection.
- Inline wrappers `ath11k_hw_get_mac_from_pdev_id()`, `ath11k_hw_mac_id_to_pdev_id()`, and `ath11k_hw_mac_id_to_srng_id()` call optional ops callbacks and fall back to zero when no callback is installed.
- `struct ath11k_fw_ie` plus `enum ath11k_bd_ie_board_type`, `enum ath11k_bd_ie_regdb_type`, and `enum ath11k_bd_ie_type` describe board/regdb firmware information-element framing. `ath11k_bd_ie_type_str()` maps the top-level IE type to a diagnostic string.
- `struct ath11k_hw_regs` defines named offsets for TCL, REO, WBM, CE, PCIe, shadow-register, and REO misc-control register blocks.
- Extern declarations expose chip-specific `ath11k_hw_ops`, `ath11k_hw_ring_mask`, CE IE/remap data, HAL parameters, register tables, and WCN6855 SAR capability.

## Control Flow

The header itself does not implement runtime flows beyond small inline dispatchers, but it defines how flows are wired. Device setup fills or selects a `struct ath11k_hw_params`; common code then follows pointers inside that structure to reach chip-specific operations, ring masks, CE maps, register offsets, and feature flags.

The inline mapping helpers are deliberately tolerant of missing callbacks. If `hw->hw_ops->get_hw_mac_from_pdev_id`, `mac_id_to_pdev_id`, or `mac_id_to_srng_id` is present, the wrapper delegates to it; otherwise it returns zero. This creates a default mapping behavior for simpler hardware while allowing complex devices to override pdev/mac/SRNG relationships.

Resource-sizing control flow is macro-based. WMI configuration code can expand macros such as `TARGET_NUM_PEERS(ab, DBS)` and `TARGET_NUM_TIDS(ab, DBS_SBS)` against the selected `ath11k_base` and `ath11k_hw_params` values. That keeps the formulas in one header while chip-specific initializers decide which mode to apply.

Register setup control flow is data-driven through `struct ath11k_hw_regs`: HAL code can use named fields rather than hard-coded offsets, while each chip supplies a matching constant table.

## Dependencies

`hw.h` includes `hal.h` and `wmi.h`. It forward-declares `struct hal_rx_desc` and `struct hal_tcl_data_cmd`, and its structures reference ath11k and kernel types such as `struct ath11k_base`, `struct target_resource_config`, `struct hal_rx_mpdu_info`, `struct rx_attention`, `struct sk_buff`, `struct ce_attr`, `struct ce_pipe_config`, `struct service_to_pipe`, `struct ce_ie_addr`, `struct ce_remap`, `struct cfg80211_sar_capa`, and fixed-width integer aliases.

The header also depends on bit macros such as `BIT()`, endian-qualified types such as `__le32`, and HAL enum types such as `enum hal_rx_buf_return_buf_manager`. Its declarations are consumed by the C implementation that binds these abstract structures to actual constants and functions.

## Integration Points

- Device-specific hardware definitions use `struct ath11k_hw_params` as the single place to publish capabilities, quirks, register tables, CE setup, and operation callbacks.
- WMI setup integrates through `struct ath11k_hw_ops::wmi_init_config` and the target resource macros.
- Datapath RX integrates through the descriptor callback set in `struct ath11k_hw_ops`; consumers can parse RX descriptors without hard-coding layout variants.
- Datapath TX integrates through `tx_mesh_enable`, `get_ring_selector`, `struct ath11k_hw_hal_params`, and ring-mask tables.
- HAL/SRNG setup integrates through `struct ath11k_hw_regs`, `struct ath11k_hw_ring_mask`, `ATH11K_CE_OFFSET(ab)`, CE configuration pointers, and CE remap metadata.
- Firmware loading and board/regdb parsing integrate through firmware filename constants, `ATH11K_BOARD_MAGIC`, `struct ath11k_fw_ie`, and the board/regdb IE enums.
- Regulatory/SAR integration is provided by the `bios_sar_capa` field in `struct ath11k_hw_params` and the exported WCN6855 SAR capability.

## Risks

- `struct ath11k_hw_params` is large and feature-dense. Adding a new chip requires correctly filling many booleans, pointers, counts, and register tables; missing defaults can lead to subtle feature enablement or initialization bugs.
- Optional inline callback fallbacks return zero. That is convenient for simple mappings but can hide missing callbacks when zero is not a valid default for a new hardware family.
- Target resource macros depend on `ab->hw_params.num_vdevs` and `ab->hw_params.num_peers`; invalid values propagate directly into firmware resource configuration.
- `struct ath11k_hw_ops` has many RX descriptor callbacks with similar names. A table initializer can compile while wiring a semantically wrong helper if the signatures match.
- Register offsets are represented as plain `u32` fields; type checking cannot distinguish offsets from different hardware blocks.
- Some constants encode firmware contracts, file names, and board-data magic values. Renaming or changing them without matching firmware expectations would break runtime behavior even if the build passes.

## Test and Build Signals

- A successful build validates that all `extern` declarations match their definitions and that every ops-table callback has the expected signature.
- Compiler coverage is especially useful for `struct ath11k_hw_ops`, `struct ath11k_hw_regs`, and `struct ath11k_hw_params` because chip definitions rely on designated initializers against these layouts.
- Runtime boot signals include successful firmware file lookup, board/regdb IE parsing, QMI/CE setup, WMI resource configuration, and SRNG initialization using the selected register table.
- Datapath signals include valid RX descriptor parsing through callbacks, correct TX ring selection, correct mesh TX command marking, and IRQ groups receiving the rings declared by the selected ring mask.
- No standalone test code is defined in this header; confidence comes from kernel compilation plus hardware-specific boot, suspend/resume, traffic, monitor, regulatory, and firmware-loading tests.
