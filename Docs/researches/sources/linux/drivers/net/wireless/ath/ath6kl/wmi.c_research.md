# Research: sources/linux/drivers/net/wireless/ath/ath6kl/wmi.c

## Purpose

This file implements the host side of the ath6kl Wireless Module Interface. It translates Linux networking, cfg80211, AP/P2P, power-management, security, roaming, scan, QoS, and test/debug operations into packed WMI commands for firmware, and translates firmware WMI events back into ath6kl core callbacks. It also owns WMI data-header manipulation, Ethernet/802.3/802.11 encapsulation conversion, implicit WMM priority stream creation, WMI synchronization points, and WMI object lifecycle.

## Important APIs/Data Structures

- `ath6kl_wmi_cmd_send()` is the central transmit path for WMI commands. It prepends `struct wmi_cmd_hdr`, encodes the firmware interface index, optionally performs sync-before or sync-after sequencing, and passes the skb to `ath6kl_control_tx()`.
- `ath6kl_wmi_control_rx()` is the central receive path for control events. It validates the command header, traces the payload, and delegates to `ath6kl_wmi_proc_events()`.
- `ath6kl_wmi_data_hdr_add()`, `ath6kl_wmi_dix_2_dot3()`, `ath6kl_wmi_dot3_2_dix()`, and `ath6kl_wmi_dot11_hdr_remove()` implement frame format conversions and WMI data-header insertion/removal.
- `ath6kl_wmi_implicit_create_pstream()`, `ath6kl_wmi_create_pstream_cmd()`, `ath6kl_wmi_delete_pstream_cmd()`, and `ath6kl_wmi_sync_point()` manage WMM access classes, fat pipes, thin streams, and data/control endpoint synchronization.
- Command builders include connection, scan, BSS filter, probed SSID, listen interval, beacon miss, power mode, key, PMKID, bitrate mask, WoW, multicast filter, AP mode, P2P remain-on-channel, management frame TX, debug, and regulatory commands.
- Event handlers include ready, connect, disconnect, BSS info, scan complete, statistics, RSSI/SNR threshold, CAC, AP PS-poll/DTIM, BA requests, P2P action/probe/status, TX completion, debug log, heartbeat, and regulatory-domain events.
- Internal tables include `wmi_rate_tbl`, `wmi_rate_tbl_mcs15`, and `up_to_ac`, mapping firmware rate indexes and 802.1D priorities to host-visible values.

## Control Flow

Outbound commands normally allocate a zeroed skb with `ath6kl_wmi_get_new_buf()`, fill a packed command payload with little-endian fields, and call `ath6kl_wmi_cmd_send()` with a WMI command id and sync policy. `ath6kl_wmi_cmd_send()` validates `if_idx`, optionally calls `ath6kl_wmi_sync_point()`, prepends the WMI command header, special-cases `WMI_OPT_TX_FRAME_CMDID` onto the best-effort data endpoint, and submits the packet to HTC through `ath6kl_control_tx()`.

Inbound control packets enter `ath6kl_wmi_control_rx()`, which checks the header length and calls `ath6kl_wmi_proc_events()`. That dispatcher consumes `struct wmi_cmd_hdr`, extracts `cmd_id` and `if_idx`, then handles global replies/events directly or falls back to `ath6kl_wmi_proc_events_vif()` for interface-specific events. The vif dispatcher resolves `if_idx` through `ath6kl_get_vif_by_index()` and then calls focused event handlers such as connect, disconnect, BSS info, scan complete, CAC, TX status, and P2P action handlers.

Transmit data preparation starts with Ethernet/DIX frames. `ath6kl_wmi_dix_2_dot3()` converts DIX EtherType framing into 802.3 plus LLC/SNAP when needed, and `ath6kl_wmi_data_hdr_add()` adds WMI metadata. For WMM, `ath6kl_wmi_implicit_create_pstream()` inspects IP TOS, layer-2 priority, and EAPOL protocol, maps the resulting user priority to an access class, updates the WMI data header, and creates an implicit pstream if that AC is not active.

Several stateful flows cross command and event handling. Connect events detect WMM IEs and call AP or STA connect callbacks; disconnect clears WMM state and forwards reason data; BSS info events inform cfg80211 and arm a scheduled-scan result timer; host sleep mode relinquishes implicit pstream credits before sending the sleep command and wakes waiters when firmware reports completion.

## Dependencies

The file depends on `core.h`, `debug.h`, `testmode.h`, `trace.h`, `../regd.h`, and `../regd_common.h`, plus Linux IP, Ethernet, skb, cfg80211, timer, endian, and wireless types. It calls ath6kl core callbacks including `ath6kl_control_tx()`, `ath6kl_ready_event()`, `ath6kl_connect_event()`, `ath6kl_disconnect_event()`, `ath6kl_scan_complete_evt()`, `ath6kl_tkip_micerr_event()`, `ath6kl_indicate_tx_activity()`, `ath6kl_debug_*()` helpers, and cfg80211 APIs such as `cfg80211_inform_bss()` and `cfg80211_sched_scan_results()`.

## Integration Points

This is the main firmware protocol adapter for ath6kl. It integrates host cfg80211/mac80211 operations with firmware through HTC endpoints and uses the `struct wmi` object stored under the ath6kl device. Other ath6kl modules call the exported command builders declared in `wmi.h`; firmware responses and events are routed back to the rest of the driver through ath6kl core callbacks. The file also integrates with regulatory handling by translating firmware regulatory codes into country hints, and with test/debug plumbing through WMI test events, firmware log events, and WMIX debug commands.

## Risks

- The code casts raw firmware buffers directly to packed structures, so every event path must keep strict length checks before dereferencing variable-length data.
- `ath6kl_get_vif_by_index()` contains a `FIXME: Locking` note despite using `list_lock`, indicating possible historical uncertainty around vif lifetime or locking context.
- WMM pstream state uses spinlock-protected fields, but some nearby comments question lock placement and assignment safety, especially when relinquishing implicit pstream credits and deleting streams.
- Many command builders assume skb headroom or variable-length allocation sizes are correct. Incorrect struct sizing or unvalidated variable lengths can corrupt protocol framing.
- Firmware capability conditionals, such as 64-bit rate masks and P2P duplex scan support, must stay aligned with `fw_capabilities` or host/firmware command ABI mismatches can occur.
- Regulatory and P2P parsing performs only local validation; malformed firmware events could still trigger ignored, incomplete, or misleading state transitions if lengths are plausible but semantic fields are bad.

## Test/Build Signals

This file builds as part of the ath6kl driver and is coupled to the declarations in `wmi.h`. Useful build signals are compiler validation of packed command structs, endian conversion use, exported prototype consistency, and absence of unresolved ath6kl core callbacks. Runtime test signals include successful firmware ready event processing, connect/disconnect cycles, scan result reporting, WMM traffic class creation/deletion, key installation, scheduled scan completion timer behavior, P2P remain-on-channel and management TX status events, WoW command acceptance, and debug/test event delivery.
