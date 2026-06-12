# Research: sources/linux/drivers/net/wireless/ath/ath10k/wmi-tlv.h

## Purpose

`wmi-tlv.h` defines the ath10k TLV-flavored WMI firmware ABI. It is a protocol contract between the Linux host driver and Qualcomm/Atheros firmware, not an implementation-heavy module. The file assigns numeric command IDs, event IDs, TLV tag IDs, service capability bits, pdev/vdev/peer parameter IDs, and packed command/event payload layouts used by the TLV WMI transport.

The header is central to hardware generations that use TLV WMI messages. It lets the rest of ath10k construct initialization, scan, virtual interface, peer, power-save, WoW, TDLS, statistics, rfkill, NLO/PNO, and management-transmit messages with the exact IDs and binary layouts expected by firmware.

## Important APIs and Data Structures

The top-level ID helpers are `WMI_TLV_CMD(grp_id)` and `WMI_TLV_EV(grp_id)`, which encode group-based command and event ranges by shifting a `wmi_tlv_grp_id` value by 12 and setting bit 0. `WMI_TLV_CMD_UNSUPPORTED`, `WMI_TLV_PDEV_PARAM_UNSUPPORTED`, and `WMI_TLV_VDEV_PARAM_UNSUPPORTED` reserve zero as the unsupported sentinel for higher-level mapping tables.

Major enum blocks define the ABI namespace:

- `enum wmi_tlv_grp_id` groups command/event spaces for scan, pdev, vdev, peer, management, BA negotiation, power save, DFS, roam, WoW, RTT, spectral, statistics, offloads, TDLS, resource manager, GPIO, NAN, extscan, mDNS, SAP offload, and related feature families.
- `enum wmi_tlv_cmd_id` assigns host-to-firmware command IDs, with each feature family starting at `WMI_TLV_CMD(<group>)` and subsequent commands auto-incrementing.
- `enum wmi_tlv_event_id` assigns firmware-to-host event IDs, using the same group-start convention through `WMI_TLV_EV(<group>)`.
- `enum wmi_tlv_pdev_param`, `enum wmi_tlv_vdev_param`, and `enum wmi_tlv_peer_param` define parameter numbers passed inside generic pdev/vdev/peer set-param commands.
- `enum wmi_tlv_peer_flags` describes association capability flags such as auth, QoS, HT/VHT, channel width, STBC, LDPC, PMF, and spatial multiplexing.
- `enum wmi_tlv_tag` is the largest namespace in the file and enumerates TLV tags for arrays, command structs, event structs, offload structs, statistics payloads, scan structures, service events, and later firmware extensions.
- `enum wmi_tlv_service` defines firmware service bits. Services `0..127` are reported in the service-ready bitmap, while services beginning at `128` are explicitly documented as arriving through `WMI_TLV_SERVICE_AVAILABLE_EVENT` before service-ready.

The generic TLV container is:

- `struct wmi_tlv`, with little-endian `len`, little-endian `tag`, and flexible `value[]`.

Service mapping helpers are the only inline code:

- `WMI_TLV_EXT_SERVICE_IS_ENABLED(wmi_svc_bmap, svc_id, len)` tests extended service bits against a little-endian bitmap.
- `SVCMAP(x, y, len)` maps a TLV service bit to a common ath10k `WMI_SERVICE_*` bit when present.
- `wmi_tlv_svc_map(const __le32 *in, unsigned long *out, size_t len)` maps the main firmware service bitmap into the driver-common service bitmap.
- `wmi_tlv_svc_map_ext(const __le32 *in, unsigned long *out, size_t len)` maps selected extended services such as spoofed MAC support, thermal throttling, management/data ACK RSSI, and extended address support.

Important packed payload families include:

- Startup and capability exchange: `struct wmi_tlv_abi_version`, `struct wmi_tlv_hw_bd_info`, `struct wmi_tlv_svc_rdy_ev`, `struct wmi_tlv_rdy_ev`, `struct wmi_tlv_resource_config`, `struct host_memory_chunk_tlv`, and `struct wmi_tlv_init_cmd`.
- Basic pdev/vdev/peer commands: `wmi_tlv_pdev_set_param_cmd`, `wmi_tlv_pdev_set_rd_cmd`, `wmi_tlv_start_scan_cmd`, `wmi_tlv_vdev_start_cmd`, `wmi_tlv_peer_create_cmd`, and `wmi_tlv_peer_assoc_cmd`.
- Management and channel events: `wmi_tlv_chan_info_event`, `wmi_tlv_mgmt_tx_compl_ev`, `wmi_tlv_mgmt_rx_ev`, and `wmi_tlv_mgmt_tx_cmd`.
- Statistics: `wmi_tlv_req_stats_cmd`, `wmi_tlv_stats_ev`, `wmi_tlv_peer_stats_extd`, `wmi_tlv_vdev_stats`, `wmi_tlv_peer_stats_info_ev`, and `wmi_tlv_peer_stats_info`.
- Power and offload features: `wmi_tlv_wow_enable_cmd`, `wmi_tlv_wow_event_info`, `wmi_tlv_wow_bitmap_pattern`, `wmi_tlv_wow_add_pattern_cmd`, `wmi_tlv_wow_del_pattern_cmd`, `wmi_tlv_wow_nlo_config_cmd`, and the NLO/ENLO parameter structures.
- TDLS and pause handling: `wmi_tdls_set_state_cmd`, `wmi_tdls_peer_update_cmd`, `wmi_tdls_peer_capab`, `wmi_tlv_tx_pause_ev`, and the related TDLS and TX-pause enums.
- Hardware controls and events: rfkill enums/fields, `wmi_tlv_rfkill_state_change_ev`, temperature command/event structures, quiet-mode command, pktlog commands, beacon/probe template commands, and diagnostic data structures.

The file ends with the external attach hook:

- `void ath10k_wmi_tlv_attach(struct ath10k *ar);`

## Control Flow

Most of the file has no runtime control flow; it is declarative ABI data. The implied control flow is the WMI lifecycle:

1. Firmware reports available services and service-ready information using TLV event IDs and payloads such as `wmi_tlv_svc_rdy_ev`.
2. The driver maps raw TLV service bits through `wmi_tlv_svc_map()` and `wmi_tlv_svc_map_ext()` into the common ath10k service bitmap.
3. The host builds TLV messages using `struct wmi_tlv` headers, the matching `WMI_TLV_TAG_STRUCT_*` tag, and one of the packed command payload structures.
4. Firmware returns events identified by `enum wmi_tlv_event_id`; event handlers parse the corresponding packed event structures and any following array TLVs.
5. Feature-specific command/event pairs handle scans, vdev lifecycle, peer association, statistics, management TX/RX, WoW, NLO, TDLS, rfkill, thermal, and other offload workflows.

The inline service mapping code is a sequence of `SVCMAP()` checks. Each check tests whether a TLV service ID is set in the input bitmap and sets the corresponding generic ath10k service bit in `out`. `wmi_tlv_svc_map_ext()` reuses the same macro but intentionally uses `WMI_TLV_MAX_SERVICE` as the base length for extended service IDs.

## Dependencies

The direct include dependency is `<linux/bitops.h>` for `BIT()`, `GENMASK()`, `FIELD_GET()`, and bit helpers used by masks and service mapping.

The header also depends on ath10k/common WMI types and constants that must be visible before or alongside this header in translation units that use it:

- fixed-width Linux endian types such as `__le16`, `__le32`, and `__le64`;
- `u8`, `u32`, `size_t`, `dma_addr_t`, and `__packed`;
- `struct ath10k`;
- WMI-common structures such as `struct wmi_mac_addr`, `struct wmi_ssid`, `struct wmi_start_scan_common`, and `struct wmi_wmm_params`;
- common service constants and helpers such as `WMI_SERVICE_IS_ENABLED`, `WMI_SERVICE_*`, and `__set_bit`;
- feature constants including `WMI_TDLS_MAX_SUPP_OPER_CLASSES`.

Because the file is an ABI header, it also depends semantically on firmware using the same command IDs, event IDs, TLV tag numbers, field order, packing, and little-endian interpretation.

## Integration Points

`ath10k_wmi_tlv_attach()` is the visible attachment point for installing TLV-specific WMI operations into an `ath10k` device instance. The surrounding driver is expected to call it when the detected firmware/hardware path uses TLV WMI.

The ID enums integrate with WMI operation tables and command builders. Higher-level ath10k code can refer to generic operations, while TLV-specific code uses these constants to populate actual firmware messages.

`wmi_tlv_svc_map()` and `wmi_tlv_svc_map_ext()` integrate firmware capability discovery with driver feature gating. Once mapped, the common service bitmap determines whether higher layers enable offloads such as WoW, NLO, TDLS, mDNS, SAP auth offload, peer statistics, thermal throttling, ACK RSSI, and address-extension support.

The packed structures integrate with TLV parser and serializer code. Many structures contain only fixed headers and counts; comments in `wmi_tlv_wow_nlo_config_cmd`, flexible arrays such as `wmi_tlv.value[]`, `wmi_tlv_bcn_prb_info.ies[]`, and `wmi_tlv_diag_item.payload[]` show that variable-length TLVs or raw payloads are appended after the fixed part.

Statistics and rate-code macros integrate with debugfs, station statistics, and telemetry paths. `WMI_TLV_GET_HW_RC_PREAM_V1`, `WMI_TLV_GET_HW_RC_NSS_V1`, and `WMI_TLV_GET_HW_RC_RATE_V1` decode firmware rate-code fields embedded in `wmi_tlv_peer_stats_info`.

## Risks

The largest risk is ABI drift. Many enum values auto-increment from group bases, so inserting an enum member in the wrong place can renumber every subsequent command, event, tag, service, or parameter and break firmware compatibility.

Endian and packing errors are high impact. Almost all wire fields are little-endian and many structs are `__packed`; using host-endian values directly or changing alignment would corrupt messages or misparse firmware responses.

Variable-length payloads require strict length validation. Structures such as `struct wmi_tlv`, beacon/probe information, diagnostic items, and NLO configuration describe data that continues after the fixed struct. Parsers must validate TLV `len`, count fields, and buffer boundaries before reading appended arrays.

Service bitmap handling is subtle because services below `WMI_TLV_MAX_SERVICE` and extended services above it come from different firmware events. A wrong `len` value or base offset can mark features available or unavailable incorrectly.

Some structures include comments like "not used yet", "no idea", or firmware-specific Windows notes. These fields are still part of the binary contract, so they should not be removed or repurposed without checking all command builders and firmware expectations.

DMA-related structures such as `ath10k_mgmt_tx_pkt_addr`, `host_memory_chunk_tlv`, and `wmi_tlv_mgmt_tx_cmd` cross host memory and firmware address boundaries. Address width, high-address fields, buffer length, and lifetime handling must be coordinated with the implementation code that allocates and sends buffers.

## Test and Build Signals

This header is primarily validated by compiling ath10k TLV WMI users. Useful build signals are C compiler errors for missing common WMI types, unknown service constants, bad enum references, struct layout mismatches caught by users, and sparse/endian warnings around `__le32`/`__le64` use.

Runtime signals come from firmware bring-up and WMI exchanges: successful service-ready parsing, successful `ath10k_wmi_tlv_attach()` operation setup, scans starting and completing, vdev creation/start events, peer association, management TX completion, channel/statistics events, WoW/NLO behavior, and absence of firmware crashes or WMI timeout errors.

Focused regression checks should exercise service bitmap mapping, command construction for fixed and variable-length TLVs, event parsing with truncated or malformed lengths, peer statistics rate-code decoding, and feature gating for extended services. Because the file is a firmware ABI definition, compatibility testing against actual TLV firmware is more meaningful than isolated unit tests.
