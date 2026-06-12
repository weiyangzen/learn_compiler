# Research: sources/linux/drivers/net/wireless/ath/ath10k/wmi-tlv.c

## Purpose

`wmi-tlv.c` implements the TLV-flavored ath10k WMI ABI. It parses TLV events from firmware, pulls typed event arguments for shared ath10k code, generates TLV-encoded command skbs, maps generic WMI command/parameter identifiers to TLV firmware values, and attaches the TLV operation table to `ar->wmi`.

## Important APIs/Data Structures

- `wmi_tlv_policies[]` defines minimum lengths for selected TLV tags and is enforced by the generic TLV iterator.
- `ath10k_wmi_tlv_iter()`, `ath10k_wmi_tlv_parse()`, `ath10k_wmi_tlv_parse_alloc()`, and `ath10k_wmi_tlv_len()` are the local parser foundation.
- `ath10k_wmi_tlv_op_rx()` is the inbound WMI event dispatcher. It strips `struct wmi_cmd_hdr`, traces the event, lets testmode consume events, and switches on TLV event IDs.
- Pull operations such as `ath10k_wmi_tlv_op_pull_scan_ev()`, `ath10k_wmi_tlv_op_pull_mgmt_rx_ev()`, `ath10k_wmi_tlv_op_pull_svc_rdy_ev()`, and `ath10k_wmi_tlv_op_pull_fw_stats()` convert TLV payloads into generic ath10k argument structures.
- Generator operations such as `ath10k_wmi_tlv_op_gen_init()`, `ath10k_wmi_tlv_op_gen_start_scan()`, `ath10k_wmi_tlv_op_gen_vdev_start()`, `ath10k_wmi_tlv_op_gen_peer_assoc()`, `ath10k_wmi_tlv_op_gen_mgmt_tx_send()`, and WoW/TDLS/spectral helpers allocate skbs and fill TLV command layouts.
- `wmi_tlv_cmd_map`, `wmi_tlv_pdev_param_map`, `wmi_tlv_peer_param_map`, `wmi_tlv_vdev_param_map`, and `wmi_tlv_peer_flags_map` translate generic ath10k names to TLV firmware constants.
- `wmi_tlv_ops` binds all implemented TLV operations to the generic `struct wmi_ops` interface.
- `ath10k_wmi_tlv_attach()` installs the TLV command maps, parameter maps, operation table, and peer flag map into `ar->wmi`.

## Control Flow

Inbound events enter `ath10k_wmi_tlv_op_rx()`. The function reads the WMI command/event ID, removes the command header, traces the payload, offers it to testmode, and dispatches recognized IDs to shared WMI handlers or TLV-specific handlers. Management RX and service-ready events transfer skb ownership to downstream handlers and return early; most other events fall through to `dev_kfree_skb()`.

TLV parsing is centralized in `ath10k_wmi_tlv_iter()`. It validates the TLV header length, checks that each TLV payload fits within the remaining buffer, optionally enforces policy minimum lengths, and calls a supplied iterator callback. Simple event pullers allocate a tag-indexed table and retrieve expected tags. More complex event formats, such as SWBA, service-ready, service-available, management TX bundle completion, peer stats, and nested host memory requests, use custom iterator callbacks to account for repeated or nested arrays.

Outbound command generation follows a repeated pattern: calculate the exact TLV command length, allocate an skb with `ath10k_wmi_alloc_skb()`, write one or more `struct wmi_tlv` headers and command payloads, convert multi-byte fields to little-endian, copy variable arrays or frame bytes, and return either the skb or an `ERR_PTR()`. The generic wrappers in `wmi-ops.h` then send these skbs using command IDs from `wmi_tlv_cmd_map`.

Attach flow is simple: `ath10k_wmi_tlv_attach()` assigns the TLV maps and `wmi_tlv_ops` to `ar->wmi`, making the generic wrappers route future WMI operations to this file.

## Dependencies

This file depends on ath10k `core.h`, `debug.h`, `mac.h`, `hw.h`, `wmi.h`, `wmi-ops.h`, `wmi-tlv.h`, `p2p.h`, `testmode.h`, and `txrx.h`, plus Linux bitfield helpers. It calls shared ath10k WMI helpers for common stat parsing, channel encoding, scan verification, WMM setup, phyerr parsing, and event handling. It also integrates with mac80211/cfg80211 for rfkill, TDLS, CSA work, and management frame semantics; IDR is used for pending management TX descriptors; spinlocks guard shared peer and pending-TX state.

## Integration Points

- `wmi-ops.h` wrappers call the functions exposed through `wmi_tlv_ops`.
- Shared event handlers such as `ath10k_wmi_event_scan()`, `ath10k_wmi_event_mgmt_rx()`, `ath10k_wmi_event_service_ready()`, and many others are invoked by the TLV RX dispatcher.
- Testmode can consume TLV events before normal handling, except ready events must continue to normal processing.
- MAC layer integration appears in TX pause handling, rfkill state propagation, TDLS teardown requests, CSA work scheduling, and management TX frame validation.
- Firmware/service integration appears in service bitmap mapping, TLV ABI version checks, host memory chunk advertisement, resource configuration, WoW configuration, peer stats, and feature-gated ACK RSSI handling.

## Risks

- TLV parsing is strict about bounds but some complex formats depend on TLV ordering, repeated `ARRAY_UINT32` meanings, or nested array interpretation. Firmware ABI drift can break parsing without compiler help.
- `ath10k_wmi_tlv_op_pull_svc_rdy_ev()` rejects unexpected TLV ABI namespace/version values with `-EOPNOTSUPP`, so firmware compatibility hinges on hard-coded ABI constants.
- Several operations are explicitly not implemented in `wmi_tlv_ops`, including legacy management TX, addba/delba helpers, GPIO config/output, and others. Generic wrappers should surface `-EOPNOTSUPP`, but wrappers without correct null checks can still be hazardous.
- Some generators have FIXME comments around scan flag inconsistencies, probe response IE alignment, beacon TSF adjustment, and management TX ACK semantics.
- Variable-length command construction relies on exact length arithmetic and 4-byte rounding. Mistakes can produce malformed firmware commands or copy beyond intended data.
- Management TX descriptor tracking uses IDR and skb control blocks; cleanup must run on all failure/completion paths to avoid stale pending entries.
- `ath10k_wmi_tlv_event_peer_delete_resp()` directly interprets `tlv_hdr->value` as an argument without the generic parser/min-length checks used elsewhere.

## Test/Build Signals

- Build coverage should ensure all TLV structures and constants from `wmi-tlv.h` match the command generators, event parsers, and maps in this file.
- Parser tests should include truncated TLV headers, oversized lengths, missing required tags, repeated arrays, nested SWBA arrays, service-ready memory requests, and peer stats extensions.
- Runtime smoke signals include WMI event traces, service-ready ABI debug output, ready event completion, scan/vdev/peer lifecycle events, management RX/TX completion, WoW wake events, rfkill updates, TDLS peer events, and stats list population.
- Firmware compatibility testing should exercise both supported and explicitly unsupported command IDs in `wmi_tlv_cmd_map`, especially features mapped to `WMI_CMD_UNSUPPORTED`.
- Error-path testing should cover allocation failures in `ath10k_wmi_alloc_skb()`, malformed firmware TLVs returning `-EPROTO`, management TX IDR allocation failure, and testmode-consumed events.
