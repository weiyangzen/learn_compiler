# Research: sources/linux/drivers/net/wireless/ath/ath12k/wmi.h

## Purpose
`wmi.h` is the ath12k host-to-firmware WMI contract. It defines TLV command IDs, event IDs, tags, packed firmware message layouts, host-side argument structures, service bits, constants, and public WMI helper prototypes used by the rest of ath12k.

## Important APIs/Data Structures
- `struct wmi_cmd_hdr`, `struct wmi_tlv`, `WMI_TLV_LEN`, `WMI_TLV_TAG`, and `ath12k_wmi_tlv_hdr()` define the common TLV framing used by WMI commands and events.
- `enum wmi_cmd_group`, `enum wmi_tlv_cmd_id`, `enum wmi_tlv_event_id`, and `enum wmi_tlv_tag` map firmware command/event namespaces to numeric identifiers.
- `struct ath12k_wmi_base` and `struct ath12k_wmi_pdev` hold WMI endpoint state, service maps, target capabilities, host memory chunks, and per-radio command routing data.
- WoW-related types include `enum wmi_wow_wakeup_event`, `enum wmi_wow_wake_reason`, `struct wmi_wow_add_pattern_cmd`, `struct wmi_wow_bitmap_pattern_params`, `struct wmi_wow_add_del_event_cmd`, `struct wmi_wow_enable_cmd`, and `struct wmi_wow_ev_arg`.
- Offload structures used during suspend include `struct wmi_pno_scan_req_arg`, `struct wmi_wow_nlo_config_cmd`, `struct wmi_hw_data_filter_arg`, `struct wmi_arp_ns_offload_arg`, `struct wmi_gtk_rekey_offload_cmd`, and `struct wmi_sta_keepalive_arg`.
- Public prototypes such as `ath12k_wmi_wow_enable()`, `ath12k_wmi_wow_add_pattern()`, `ath12k_wmi_wow_add_wakeup_event()`, `ath12k_wmi_wow_config_pno()`, `ath12k_wmi_arp_ns_offload()`, and `ath12k_wmi_gtk_rekey_offload()` are consumed by `wow.c`.

## Control Flow
This header has no runtime flow by itself. It enables runtime flow by standardizing how callers allocate TLV buffers, fill packed command structures, submit them with `ath12k_wmi_cmd_send()`, and parse firmware events against declared event/tag IDs. Inline helpers convert signed little-endian values, extract pdev/link IDs from packed capability fields, and stringify WoW event/reason enums for diagnostics.

## Dependencies
- Includes `<net/mac80211.h>`, `htc.h`, and `cmn_defs.h`.
- Uses Linux integer, endian, bitfield, packed-structure, bitmap, completion, waitqueue, list, network, and IEEE 802.11 types.
- Relies on firmware ABI stability: packed layouts, enum values, TLV tags, and command IDs must match firmware expectations.

## Integration Points
- `wmi.c` is the expected implementation site for the prototypes and event parsing.
- `wow.c` depends on the WoW, PNO, ARP/NS, GTK, hardware filter, keepalive, vdev type, and tx/rx mode definitions.
- mac80211-facing ath12k files use WMI vdev, peer, scan, regulatory, key, management-frame, TWT, spectral, MLO, and power-control structures to translate kernel operations into firmware commands.
- Service bits such as `WMI_TLV_SERVICE_WOW`, `WMI_TLV_SERVICE_D0WOW`, `WMI_TLV_SERVICE_UNIFIED_WOW_CAPABILITY`, `WMI_TLV_SERVICE_HW_DATA_FILTERING`, and NLO-related service checks gate optional features.

## Risks
- ABI drift is the dominant risk: changing enum order, tag IDs, field sizes, packing, or endian annotations can silently break firmware communication.
- The header is very broad, so unrelated changes can affect many ath12k subsystems at compile time.
- WoW limits such as `WOW_MAX_PATTERN_SIZE`, PNO limits, IPv4/IPv6 offload counts, and keepalive intervals must remain consistent with both cfg80211 inputs and firmware capacity.
- Stringifying helpers return `NULL` for unknown values, so callers must tolerate unexpected firmware event values.

## Test/Build Signals
- Build coverage should include ath12k with WMI users enabled and `CONFIG_PM` paths that compile WoW callers.
- Suspend/resume testing with WoW, magic packet, pattern match, net-detect, ARP/NS offload, GTK rekey offload, and keepalive exercises the declarations most tightly coupled to `wow.c`.
- Firmware boot/service-ready logs and WMI command failures are key integration signals because most issues surface as rejected commands or unparsed events rather than local syntax errors.
