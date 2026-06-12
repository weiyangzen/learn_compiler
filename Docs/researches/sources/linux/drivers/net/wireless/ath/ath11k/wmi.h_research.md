# Research: sources/linux/drivers/net/wireless/ath/ath11k/wmi.h

## Purpose
`wmi.h` is the central ath11k host-to-firmware WMI contract. It defines TLV framing, command and event IDs, firmware service/resource limits, command payload structures, event payload structures, and the public WMI helper prototypes used by ath11k MAC, data path, regulatory, debug, WoW, thermal, spectral, TWT, SAR, and firmware-management code.

## Important APIs/Data Structures
- TLV framing uses `struct wmi_cmd_hdr`, `struct wmi_tlv`, `WMI_TLV_LEN`, `WMI_TLV_TAG`, `TLV_HDR_SIZE`, and group macros such as `WMI_TLV_CMD()` and `WMI_TLV_EV()`.
- Command namespace is organized by `enum wmi_cmd_group` and large command/event enumerations such as `enum wmi_tlv_cmd_id`; IDs are group-relative and must stay aligned with firmware ABI expectations.
- `struct ath11k_wmi_base` owns per-radio WMI state, completions (`service_ready`, `unified_ready`), service bitmaps, target resource config, memory chunks, endpoint IDs, and target capabilities.
- `struct target_resource_config` carries host-requested firmware resource sizing, including vdev/peer counts, offload limits, decap mode, BSS color, TWT, EMA, multicast, and WoW capacity fields.
- WoW-related firmware ABI appears in this header: `enum wmi_wow_wakeup_event`, `enum wmi_wow_wake_reason`, `struct wmi_wow_add_del_event_cmd`, `struct wmi_wow_enable_cmd`, `struct wmi_wow_bitmap_pattern`, `struct wmi_pno_scan_req`, ARP/NS offload tuples, GTK rekey structures, and keepalive structures.
- Public command helpers include lifecycle calls (`ath11k_wmi_attach`, `ath11k_wmi_connect`, `ath11k_wmi_cmd_init`), vdev/peer operations, scan commands, regulatory/SAR commands, WoW commands, debuglog, spectral, TWT, DMA ring config, and keepalive.

## Control Flow
This header does not implement control flow, but it defines the message shapes used by control paths elsewhere. Callers allocate WMI SKBs with `ath11k_wmi_alloc_skb()`, fill one of the packed command structures plus nested TLVs, and send through `ath11k_wmi_cmd_send()`. Receive paths parse firmware TLVs with `ath11k_wmi_tlv_parse_alloc()` into the event-specific structures declared here.

The boot flow implied by prototypes is: attach/connect WMI, wait for service-ready and unified-ready completions, initialize target resources, then issue runtime commands for MAC, scan, vdev, peer, regulatory, and data-path features. WoW control uses the same WMI pipe: configure wake events/patterns/offloads, issue `ath11k_wmi_wow_enable()`, and later send `ath11k_wmi_wow_host_wakeup_ind()`.

## Dependencies
The header includes `<net/mac80211.h>` and `htc.h`, and forward-declares core ath11k structs to avoid broader include coupling. It depends heavily on Linux bit macros, packed structure layout, endian-aware firmware fields, Ethernet constants, and firmware-defined ABI values. Many structures refer to mac80211/cfg80211 concepts such as vdevs, peers, channels, rates, regulatory domains, TWT, WoWLAN, and scan plans.

## Integration Points
- `wow.c` consumes the WoW, PNO, hardware data filter, ARP/NS offload, GTK rekey, and keepalive definitions and prototypes.
- MAC and peer code use the vdev, peer, scan, association, key, WMM, beacon, FILS, and regulatory command interfaces.
- Data-path/debug modules use DMA ring, pktlog, spectral, firmware stats, debuglog, and direct-buffer release structures.
- BIOS/SAR and regulatory flows use SAR/GEO/TPC prototypes and structures.
- Firmware boot and service negotiation depend on `ath11k_wmi_base`, service maps, target capabilities, and resource configuration.

## Risks
- This file is an ABI boundary: structure packing, field order, enum values, and TLV lengths are firmware-visible and high risk to change.
- The header is broad and shared by many subsystems, so small type or macro changes can break unrelated build targets.
- Large fixed-size arrays and firmware limits must remain consistent with both cfg80211 input validation and firmware expectations.
- WoW pattern offsets and native Wi-Fi conversion constants are sensitive to 802.3/802.11 header layout assumptions.
- Many prototypes accept raw IDs and buffers; caller-side validation is essential because the header itself cannot enforce object lifetime, lock state, or bounds.

## Test/Build Signals
- Compile coverage comes from building ath11k with combinations of `CONFIG_PM`, debugfs, tracing, testmode, thermal, coredump, and ACPI/SAR users.
- Useful behavioral signals are WMI service-ready/unified-ready success during probe, scan/vdev/peer operation, WoW suspend/resume, GTK rekey status events, SAR command acceptance, and firmware stats parsing.
- ABI regressions often appear as firmware command failures, malformed TLV warnings, timeouts waiting for WMI completions, or device restart during normal MAC operations.
