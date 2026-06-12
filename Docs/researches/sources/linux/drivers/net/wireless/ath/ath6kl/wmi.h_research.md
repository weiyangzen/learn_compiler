# Research: sources/linux/drivers/net/wireless/ath/ath6kl/wmi.h

## Purpose

This header defines the ath6kl WMI protocol ABI used between the host driver and firmware. It contains protocol constants, endian helpers, WMI object state, packed command/event payloads, command and event identifiers, data-header accessors, QoS definitions, P2P/AP/power/security structures, extended WMIX structures, and public prototypes implemented by `wmi.c`.

## Important APIs/Data Structures

- `struct wmi` is the host WMI state object. It stores pstream/fat-pipe state, parent `struct ath6kl`, current power mode, WMI control endpoint, signal threshold settings, WMM state, probe SSID state, cached management frame data, and saved power mode.
- `struct wmi_data_hdr` is the data-path header. Its bitfields encode message type, user priority, power-save/more-data flags, data type, sequence number, A-MSDU state, metadata version, interface index, trigger, and EOSP.
- `struct wmi_cmd_hdr` is the control-path header with command id, interface id in `info1`, and a reserved alignment field.
- `enum wmi_cmd_id` and `enum wmi_event_id` assign firmware ABI ids for host commands and firmware events/replies.
- Packed command structures cover connect/reconnect, keys, scan, BSS filter, power, WMM streams, threshold configuration, bitrate masks, multicast filters, HT capabilities, IP addresses, host sleep, WoW, AP operations, management frame TX, P2P, and regulatory commands.
- Packed event structures cover ready, connect/disconnect, BSS info, errors, pstream timeout, neighbor reports, MIC errors, scan complete, stats, thresholds, roam tables, CAC, AP lists, TX completion, BA requests, AP power-save, P2P, and WMIX.
- Inline helpers such as `wmi_data_hdr_get_up()`, `wmi_data_hdr_set_up()`, `wmi_data_hdr_get_dot11()`, `wmi_data_hdr_get_seqno()`, `wmi_data_hdr_is_amsdu()`, `wmi_data_hdr_get_meta()`, `wmi_data_hdr_get_if_idx()`, and `wmi_cmd_hdr_get_if_idx()` centralize field extraction.

## Control Flow

The header itself does not execute logic, but it defines the contracts used by WMI control flow. Outbound command builders fill one of the packed `struct wmi_*_cmd` payloads, pass it to `ath6kl_wmi_cmd_send()`, and rely on `struct wmi_cmd_hdr` plus `enum wmi_cmd_id` to identify the operation to firmware. Inbound firmware events arrive with the same command header shape, and dispatchers use `enum wmi_event_id` values and the packed event structures to validate and decode the payload.

Data flow uses `struct wmi_data_hdr` before packet payloads. The bit masks and accessors in this header define how `wmi.c` records QoS priority, metadata version, firmware interface index, and data type. WMM pstream control uses `WMM_NUM_AC`, access-class constants, `WMI_IMPLICIT_PSTREAM`, and the create/delete pstream structures to coordinate endpoint activity with firmware.

## Dependencies

The header includes `<linux/ieee80211.h>` and `htc.h`. It depends on Linux packed structure conventions, endian types such as `__le16` and `__le32`, skb forward declarations from included driver/kernel headers, cfg80211/mac80211 enums such as `nl80211_band`, and ath6kl-specific types such as `struct ath6kl`, `struct ath6kl_vif`, `struct ath6kl_htcap`, and firmware capability consumers from surrounding headers.

## Integration Points

`wmi.h` is the shared ABI boundary between `wmi.c`, other ath6kl driver modules, and firmware. Other driver files include it to submit WMI operations through the declared APIs. The command/event identifiers and packed layouts must match firmware exactly. The public prototypes expose connection management, scan setup, security key handling, power management, WoW, AP mode, P2P, management-frame TX, multicast filtering, regulatory setting, statistics, and lifecycle operations to the rest of ath6kl.

## Risks

- Packed structures form a firmware ABI. Any layout, field width, enum id, or endian change can silently break host/firmware communication.
- Variable-length arrays such as `data[]`, `ch_list[]`, `ie_info[]`, and one-element list placeholders require callers to use correct `struct_size()` or explicit size calculations.
- The header defines signed little-endian wrapper types `a_sle16` and `a_sle32` because Linux lacks signed endian typedefs; misuse without the conversion helpers can produce incorrect roaming or threshold values.
- Several data-header fields share bits with different TX/RX meanings, such as more-data versus power-save and trigger versus EOSP, so callers must preserve direction-specific semantics.
- Duplicate public prototypes are present for some functions, such as `ath6kl_wmi_set_appie_cmd()` and `ath6kl_wmi_get_challenge_resp_cmd()`, which is harmless to C but can obscure API review.

## Test/Build Signals

Compile-time signals include successful inclusion by `wmi.c` and other ath6kl files, no packed-structure type mismatches, and no prototype drift from implementations. Runtime signals are protocol-level: firmware accepts command ids, events decode to expected lengths, vif indexes are extracted correctly, WMM priorities round-trip through data headers, and command builders using variable-length structures generate payload lengths accepted by firmware.
