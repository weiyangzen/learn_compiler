# Research: sources/linux/drivers/net/wireless/ath/wil6210/wmi.c

## Purpose

`wmi.c` is the runtime implementation of the WIL6210 Wireless Module Interface. It translates driver operations into firmware mailbox commands, receives firmware mailbox events, dispatches unsolicited events to driver handlers, and exposes higher-level helpers for connection management, scans, management frame transmit/receive, power management, ring configuration, link statistics, temperature reads, LED control, and block-ack negotiation.

The file also owns firmware address remapping for Sparrow, Talyn, and Talyn-MB devices. Those mappings let host code validate and translate firmware/ucode linker addresses into BAR-relative host addresses before copying mailbox data.

## Important APIs and Data Structures

- Module parameters: `max_assoc_sta`, `agg_wsize`, and `led_id` tune AP association limits, automatic Tx block-ack behavior, and LED control.
- Firmware maps: `sparrow_fw_mapping`, `sparrow_d0_mac_rgf_ext`, `talyn_fw_mapping`, `talyn_mb_fw_mapping`, and mutable `fw_mapping` define valid firmware memory ranges and host offsets.
- Address helpers: `wil_find_fw_mapping()`, `wmi_buffer_block()`, `wmi_buffer()`, `wmi_addr()`, and `wmi_read_hdr()` validate alignment, BAR bounds, and remapping before I/O access.
- Command transport: `wmi_send()` serializes fire-and-forget commands through `wil->wmi_mutex`; `wmi_call()` sends a command and waits for a specific reply event using `wil->reply_id`, `wil->reply_mid`, `wil->reply_buf`, `wil->wmi_call`, and `wil->wmi_ev_lock`.
- Event transport: `wmi_recv_cmd()` copies firmware mailbox events into `struct pending_wmi_event` nodes on `wil->pending_wmi_ev`; `wmi_event_worker()` drains the list in workqueue context and calls `wmi_event_handle()`.
- Event dispatch table: `wmi_evt_handlers[]` maps selected `WMI_*_EVENTID` values to handlers for ready, scan completion, connect/disconnect, EAPOL, BA, ADDBA/DELBA, ring enable, scheduled scan, link stats, FT roaming, and link monitor events.
- Driver-facing WMI helpers include `wmi_pcp_start()`, `wmi_pcp_stop()`, `wmi_set_ssid()`, `wmi_get_ssid()`, `wmi_set_channel()`, `wmi_p2p_cfg()`, `wmi_start_listen()`, `wmi_start_search()`, `wmi_stop_discovery()`, `wmi_add_cipher_key()`, `wmi_set_ie()`, `wmi_rx_chain_add()`, `wmi_disconnect_sta()`, `wmi_suspend()`, `wmi_resume()`, `wmi_port_allocate()`, `wmi_start_sched_scan()`, `wmi_mgmt_tx()`, EDMA ring add helpers, `wmi_link_stats_cfg()`, and `wmi_set_cqm_rssi_config()`.

## Control Flow

For outbound commands, callers build a `struct wmi_*_cmd`, usually with little-endian fields, then call `wmi_send()` or `wmi_call()`. The internal send path validates mailbox readiness and suspend/reset state, reserves a mailbox Tx descriptor, writes a `wil6210_mbox_hdr` plus `wmi_cmd_hdr` plus payload into firmware-visible memory, advances the Tx head, emits a trace event, and raises the firmware mailbox interrupt.

For synchronous calls, `wmi_call()` sets the expected reply id and MID under `wmi_ev_lock`, sends the command, and waits for `wil->wmi_call`. When `wmi_recv_cmd()` later sees a matching event, it optionally copies the reply bytes into the caller buffer, completes the wait, and avoids queueing that event as unsolicited work.

Inbound events arrive in IRQ-thread context through `wmi_recv_cmd()`. This function checks mailbox readiness and suspend state, walks the Rx mailbox ring, reads descriptors and headers through the address-remapping helpers, copies event payloads into heap memory, returns ownership of descriptors to firmware, advances the Rx tail, and either completes a synchronous reply or queues the event to `wil->wmi_wq`.

`wmi_event_worker()` runs outside IRQ context, removes pending events from the list, and sends each to `wmi_event_handle()`. The handler validates WMI mailbox type and minimum length, resolves broadcast MID to zero, finds the `wil6210_vif`, and invokes `wmi_evt_call_handler()`. Unmatched events are logged as unhandled.

The individual event handlers bridge firmware state into Linux networking subsystems. For example, `wmi_evt_ready()` completes firmware bring-up, `wmi_evt_rx_mgmt()` reports BSS or management frames to cfg80211, `wmi_evt_scan_complete()` completes cfg80211 scans, `wmi_evt_connect()` sets station state and initializes Tx rings, `wmi_evt_disconnect()` tears down connection state, `wmi_evt_eapol_rx()` injects EAPOL frames, and link-stat handlers parse variable WMI records into driver statistics.

## Dependencies

This file depends on `wil6210.h` for core device state, status bits, mailbox registers, VIF/station data, and firmware mapping declarations; `txrx.h` for ring and Tx/Rx helpers; `wmi.h` for firmware ABI command/event ids and payload layouts; and `trace.h` for WMI tracepoints. It also relies on Linux cfg80211/mac80211-facing APIs, netdevice carrier APIs, workqueues, completions, mutexes, spinlocks, timers, endian conversion helpers, flexible-array sizing helpers, and MMIO copy/read/write helpers.

Firmware protocol compatibility is a major dependency. Many paths assume event payload layouts from `wmi.h`, exact reply ids, status enum values, and MID semantics. Capability checks such as `WMI_FW_CAPABILITY_PNO`, `WMI_FW_CAPABILITY_MGMT_RETRY_LIMIT`, `WMI_FW_CAPABILITY_AP_SME_OFFLOAD_PARTIAL`, and `WMI_FW_CAPABILITY_AMSDU` gate feature use.

## Integration Points

- Reset and firmware load code waits on `wil->wmi_ready`, which `wmi_evt_ready()` completes after validating MID count and max associated station support.
- cfg80211 integration occurs through scan completion, BSS reporting, management Rx/Tx callbacks, connection result reporting, scheduled scan results, and CQM RSSI notifications.
- Tx/Rx ring setup integrates with normal DMA and enhanced DMA paths through `wmi_rx_chain_add()`, status ring helpers, descriptor ring helpers, and ring enable events.
- Power management integrates through `wmi_suspend()`, `wmi_resume()`, `wil_is_wmi_idle()`, suspend statistics, and resume trigger reporting.
- AP/P2P/multi-VIF setup integrates through PCP start/stop, P2P discovery commands, and WMI port allocate/delete helpers.
- Security and association paths integrate through cipher key commands, EAPOL receive handling, FT IE updates, and disconnect/new-station commands.

## Risks

- Mailbox handling is concurrency-sensitive: command serialization, reply matching, IRQ-side event capture, worker-side event processing, and event flush all share state protected by different locks.
- Firmware payloads contain variable-length arrays. Several handlers validate lengths, but changes to firmware ABI or missing bounds checks could lead to bad parsing or rejected events.
- Address remapping must stay synchronized with device families and `MAX_FW_MAPPING_TABLE_SIZE`; invalid map ordering can make host MMIO access fail or target the wrong region.
- Synchronous calls can timeout and leave higher-level operations partially complete. Some paths treat disconnect timeout as a firmware error and start recovery.
- Feature gating is scattered. Calling a helper without checking the matching firmware capability may return `-ENOTSUPP` or fail later through firmware status.
- Many helpers use MIDs from VIFs or the main netdev. Incorrect MID/VIF resolution can route commands or events to the wrong virtual interface.

## Test and Build Signals

- Compile coverage should catch missing WMI structs, enum names, tracepoint declarations, helper prototypes, and endian type mismatches between `wmi.c` and `wmi.h`.
- Runtime bring-up signal is `WMI_READY_EVENTID` reaching `wmi_evt_ready()` and completing `wil->wmi_ready`.
- WMI transport health is visible through `wmi_echo()`, `wmi_call()` completion logs, timeout logs, and `trace_wil6210_wmi_cmd` / `trace_wil6210_wmi_event`.
- Scan, connect, management Tx/Rx, scheduled scan, suspend/resume, and ring configuration each have explicit reply-status checks that surface firmware rejection as negative errno or logged failures.
- No standalone unit tests are present in this file; practical validation requires driver build plus hardware/firmware exercise of mailbox command/reply and unsolicited event paths.
