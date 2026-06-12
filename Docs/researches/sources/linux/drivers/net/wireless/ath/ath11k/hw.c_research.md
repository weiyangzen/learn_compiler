# Research: sources/linux/drivers/net/wireless/ath/ath11k/hw.c

## Purpose

`hw.c` implements the ath11k hardware-variant layer. It supplies per-chip operation tables, descriptor accessors, WMI target resource initialization, REO setup routines, interrupt ring masks, Copy Engine firmware pipe maps, register-offset tables, HAL ring-to-buffer-manager parameters, and WCN6855 SAR capability data. The file is mostly a hardware contract implementation: common ath11k code can call through `ath11k_hw_ops`, `ath11k_hw_regs`, `ath11k_hw_ring_mask`, and `ath11k_hw_hal_params` without embedding chip-specific register layouts or RX descriptor bit positions.

## Important APIs and Data Structures

- `ipq8074_ops`, `ipq6018_ops`, `qca6390_ops`, `qcn9074_ops`, `wcn6855_ops`, `wcn6750_ops`, and `ipq5018_ops` are the exported `struct ath11k_hw_ops` instances. They select the correct WMI initializer, pdev/mac mapping helpers, TX mesh bit setter, RX descriptor accessors, REO setup function, MPDU peer-id accessor, address-2 helpers, and TX ring selector for each supported family.
- `ath11k_init_wmi_config_ipq8074()` and `ath11k_init_wmi_config_qca6390()` populate `struct target_resource_config` with firmware resource limits such as vdevs, peers, TIDs, chain masks, decap mode, offload counts, multicast limits, beacon offload, TWT, EMA, and WMI flag bits.
- RX descriptor helper families for IPQ8074, QCN9074/IPQ5018/WCN6750, and WCN6855 read fields from `struct hal_rx_desc` union members (`u.ipq8074`, `u.qcn9074`, `u.wcn6855`). They expose first/last MSDU, L3 padding, header status, encryption type, decap type, mesh control, LDPC, MPDU sequence-control validity, frame-control validity, sequence number, MSDU length, SGI, MCS, bandwidth, frequency metadata, packet type, NSS, TID, peer ID, PPDU ID, attention TLV, payload pointer, address-2 validity, and address-2 pointer.
- `ath11k_hw_ipq8074_reo_setup()`, `ath11k_hw_wcn6855_reo_setup()`, and `ath11k_hw_ipq5018_reo_setup()` program REO routing and aging registers through `ath11k_hif_read32()` and `ath11k_hif_write32()`.
- `ath11k_hw_ring_mask_ipq8074`, `ath11k_hw_ring_mask_qca6390`, `ath11k_hw_ring_mask_qcn9074`, and `ath11k_hw_ring_mask_wcn6750` describe which external IRQ group owns TX, RX monitor status, RX, RX error, RX WBM release, REO status, RXDMA-to-host, and host-to-RXDMA rings.
- `ath11k_target_ce_config_wlan_*` arrays describe target firmware Copy Engine pipes, directions, entry counts, maximum bytes, and flags. `ath11k_target_service_to_ce_map_wlan_*` arrays map HTC service IDs to CE pipes and directions.
- `ipq8074_regs`, `qca6390_regs`, `qcn9074_regs`, `wcn6855_regs`, `wcn6750_regs`, and `ipq5018_regs` export register offsets for TCL, REO, WBM, CE, PCIe, shadow, and REO misc control areas.
- `ath11k_hw_hal_params_ipq5018`, `ath11k_hw_hal_params_ipq8074`, `ath11k_hw_hal_params_qca6390`, and `ath11k_hw_hal_params_wcn6750` bind RX buffer return managers and TCL-to-WBM RBM maps.
- `ath11k_ce_ie_addr_ipq8074`, `ath11k_ce_ie_addr_ipq5018`, and `ath11k_ce_remap_ipq5018` provide CE interrupt-enable addressing and IPQ5018 CE window remapping metadata.
- `ath11k_hw_sar_capa_wcn6855` exposes WCN6855 SAR power-limit frequency ranges to cfg80211.

## Control Flow

Hardware selection happens outside this file through exported constant tables, but the local flow is table-driven. Once a device's `ath11k_hw_params` points at one of the exported ops tables, common code calls function pointers rather than branching on chip IDs.

WMI startup control flow runs through `hw_ops->wmi_init_config`. IPQ8074-style devices compute peer and TID resources from `ab->num_radios`, choosing SINGLE, DBS, or DBS_SBS sizing, and select raw or native Wi-Fi decap based on `ATH11K_FLAG_RAW_MODE`. QCA6390-style devices use smaller fixed peer/TID/offload values and set a similar baseline of timeout, scan, roaming, WOW, TDLS, multicast filter, and BSS channel flags.

RX datapath control flow runs through descriptor accessor callbacks. The IPQ8074, QCN9074, and WCN6855 helper families all expose the same semantic data but use different union members and bit definitions. The ops table chooses the correct accessor family, so receive processing can ask for fields like MSDU length or encryption type without knowing the descriptor layout.

REO setup control flow reads the REO general/misc control registers, enables aging list and aging flush handling, routes fragments to `HAL_SRNG_RING_ID_REO2SW1`, writes four aging thresholds to `HAL_DEFAULT_REO_TIMEOUT_USEC`, and programs destination ring hash maps. IPQ8074 uses three-bit hash entries and writes all four destination control registers with `FIELD_PREP`; WCN6855 uses four-bit hash entries, puts fragment destination selection in `HAL_REO1_MISC_CTL`, and writes destination control indexes 2 and 3; IPQ5018 uses a four-bit-shifted ring map while still programming the fragment destination through `HAL_REO1_GEN_ENABLE`.

TX ring selection is another ops-table callback. Most variants use `ath11k_hw_ipq8074_get_tcl_ring_selector()`, returning `smp_processor_id()` as the selector. WCN6750 uses `skb_get_hash()` so packets from the same flow tend to stay on the same TCL ring.

## Dependencies

This file includes Linux bit helpers and ath11k internal headers: `core.h`, `ce.h`, `hif.h`, `hal.h`, and `hw.h`. It depends heavily on constants, masks, and structures declared elsewhere in the ath11k HAL/WMI/CE layers, including `struct ath11k_base`, `struct target_resource_config`, `struct hal_rx_desc`, `struct hal_rx_mpdu_info`, `struct hal_tcl_data_cmd`, `struct ce_pipe_config`, `struct service_to_pipe`, `struct ce_ie_addr`, `struct ce_remap`, `struct cfg80211_sar_capa`, and many `HAL_*`, `RX_*`, `WMI_*`, `ATH11K_HTC_SVC_ID_*`, and `PIPEDIR_*` macros.

Endian conversion is explicit through `__le16_to_cpu()`, `__le32_to_cpu()`, `__cpu_to_le32()`, and `__cpu_to_le32()` initializers. Register programming depends on `ath11k_hif_read32()` and `ath11k_hif_write32()`. Bitfield extraction and insertion use `FIELD_GET()` and `FIELD_PREP()`. The TX ring selector depends on `smp_processor_id()` and, for WCN6750, `skb_get_hash()`.

## Integration Points

- The ops tables integrate with `struct ath11k_hw_params` in `hw.h`; each device definition can point at the exported `*_ops`, `*_regs`, `*_ring_mask`, and `*_hal_params` objects.
- WMI initialization integrates with firmware boot/resource negotiation by filling `struct target_resource_config`.
- RX descriptor callbacks integrate with receive, monitor, decap, stats, mesh, and peer lookup paths that need descriptor fields but should not know chip-specific descriptor layouts.
- REO setup integrates with hardware initialization through HIF register access and HAL register-offset macros.
- CE pipe and service maps integrate with HTC/WMI/HTT firmware transport setup.
- Ring masks integrate with interrupt configuration and NAPI/IRQ group assignment.
- Register tables integrate with SRNG setup and hardware ring programming, including TCL, REO, WBM, CE, PCIe, and shadow-register paths.
- SAR capability data integrates with cfg80211 regulatory power handling for WCN6855.

## Risks

- Descriptor accessor tables must match the actual HAL descriptor layout for each chip. A wrong union member or bit mask can silently corrupt RX metadata such as peer ID, sequence number, encryption type, or MSDU length.
- The ops tables intentionally share helpers across families; for example IPQ5018 and WCN6750 reuse many QCN9074 descriptor helpers. That reduces duplication but makes family-specific exceptions easy to miss.
- REO setup writes raw hardware registers. An incorrect hash map width, fragment destination field, or register offset can misroute traffic, break reorder handling, or cause RX stalls.
- CE pipe arrays and service maps are firmware contracts. Mismatched directions, pipe numbers, entry counts, or terminators can break boot-time HTC/WMI/HTT communication.
- `ath11k_init_wmi_config_ipq8074()` has a fallback branch for unexpected `ab->num_radios`; if new devices do not fit the existing 2-radio/3-radio assumptions, resource sizing may be wrong.
- TX ring selection by CPU ID can reorder a flow if the sending task migrates; WCN6750 explicitly addresses that by hashing the SKB, but other variants keep the CPU selector.
- Register-offset tables are large and manually maintained, making copy/paste errors or omitted fields difficult to catch by local inspection.

## Test and Build Signals

- A useful build signal is successful compilation of this file with `hw.h`, `hal.h`, `wmi.h`, `ce.h`, `hif.h`, and `core.h`, because the ops-table initializers, exported register tables, CE maps, and callback signatures are all type-checked.
- Runtime boot signals include successful firmware start, WMI resource configuration acceptance, CE/HTC service bring-up, and absence of ring initialization failures.
- Datapath signals include successful TX over configured TCL rings, RX without descriptor parse errors, valid peer IDs/TIDs, stable reorder behavior, and monitor/status ring interrupts on the expected IRQ groups.
- Chip-specific smoke coverage should include at least one representative for IPQ8074-style descriptors, QCN9074/IPQ5018-style descriptors, WCN6855 descriptors, and WCN6750 flow-hash ring selection.
- No standalone tests are present in this source file; validation is primarily kernel build coverage plus hardware/firmware boot and traffic tests.
