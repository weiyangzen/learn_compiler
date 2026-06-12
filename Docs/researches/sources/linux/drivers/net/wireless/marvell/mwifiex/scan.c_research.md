# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/scan.c

## Purpose

`scan.c` implements mwifiex scan command construction, scan response parsing, background/scheduled scan support, extended scan handling, security compatibility checks, cfg80211 BSS reporting, and current-BSS beacon preservation. It bridges cfg80211 scan requests, mwifiex command queues, firmware scan TLVs, and cfg80211's BSS cache.

## Important APIs and Data Structures

- `union mwifiex_scan_cmd_config_tlv` provides a fixed maximum allocation for `struct mwifiex_scan_cmd_config` plus all scan TLVs this file may append.
- `mwifiex_scan_networks()` is the central scan entry point. It builds scan configuration, queues one or more firmware scan commands, and optionally waits for internal scans.
- `mwifiex_config_scan()` builds fixed scan fields and TLVs for SSID filters, BSSID filters, channel gaps, random MAC, BSS mode, probe count, HT capability, vendor IEs, and channel lists.
- `mwifiex_scan_channel_list()` splits the channel list into firmware-sized chunks, appends per-band rates, and sends `HostCmd_CMD_802_11_SCAN` or `HostCmd_CMD_802_11_SCAN_EXT`.
- `mwifiex_cmd_802_11_scan()` and `mwifiex_cmd_802_11_scan_ext()` serialize prepared scan configs into host command buffers.
- `mwifiex_ret_802_11_scan()` parses legacy scan responses and updates cfg80211.
- `mwifiex_ret_802_11_scan_ext()` handles extended scan command completion and channel statistics; actual extended BSS results arrive through `mwifiex_handle_event_ext_scan_report()`.
- `mwifiex_cmd_802_11_bg_scan_config()`, `mwifiex_stop_bg_scan()`, and `mwifiex_cmd_802_11_bg_scan_query()` implement background/scheduled scan commands.
- `mwifiex_update_bss_desc_with_ie()` parses beacon/probe-response IEs into `struct mwifiex_bssdescriptor`.
- `mwifiex_check_network_compatibility()` and helper predicates compare scanned BSS security/mode against current private interface settings.
- `mwifiex_cmd_append_vsie_tlv()`, `mwifiex_save_curr_bcn()`, and `mwifiex_free_curr_bcn()` are shared utilities used by scan, association, and current-BSS maintenance paths.

## Control Flow

Scan requests enter through `mwifiex_request_scan()` for IOCTL-style internal requests or through higher cfg80211 paths that ultimately call `mwifiex_scan_networks()`. The code rejects overlapping scans, scans blocked during association, surprise removal, and command-timeout state. It then marks `adapter->scan_processing`, allocates scan config and channel arrays, calls `mwifiex_config_scan()`, and sends one or more firmware commands through `mwifiex_scan_channel_list()`.

`mwifiex_config_scan()` first builds common TLVs. User-supplied SSID and BSSID filters make the scan filtered, allowing more channels per command. Empty wildcard SSIDs remain unfiltered. Random MAC, scan channel gap, BSS mode, probe count, HT capability, and vendor-specific IE TLVs are appended when configured. If the user supplies channels, those are converted to firmware channel parameters with passive/active mode and duration; otherwise, the channel list is derived from `wiphy` bands and regulatory channel flags.

`mwifiex_scan_channel_list()` walks the prepared channel list and chunks it by `max_chan_per_scan`. It skips CSA-closed channels, limits total scan time per command, treats channels 1, 6, and 11 specially for unfiltered scans, appends rates for the current radio type, sends the command, and leaves command nodes in `adapter->scan_pending_q` for serialized execution.

Legacy scan responses enter `mwifiex_ret_802_11_scan()`. It validates the number of BSS entries, locates optional TSF and channel-band TLVs, optionally allocates wowlan network-detection match storage, then loops through each firmware BSS descriptor and calls `mwifiex_parse_single_response_buf()`. That parser validates beacon length, extracts BSSID, RSSI, timestamp, beacon period, capability bits, finds the DS parameter channel IE, maps channel and band to frequency, and calls `cfg80211_inform_bss()`. It stores mwifiex-private band/TSF metadata in `bss->priv`, updates current-BSS params when the connected BSSID appears, and records hidden-SSID passive channels for follow-up active scans.

Scan completion is controlled by `mwifiex_check_next_scan_command()`. It either promotes the next pending scan command, aborts pending work when requested, or clears `scan_processing`, triggers hidden-SSID active scan follow-up, completes internal scan waiters, and calls `cfg80211_scan_done()` for external scan requests.

Extended scan command responses use `mwifiex_ret_802_11_scan_ext()` only for command completion and channel statistics TLVs. BSS records are delivered later through `mwifiex_handle_event_ext_scan_report()`, which parses event TLVs, extracts optional RSSI/TSF/radio metadata, then reuses `mwifiex_parse_single_response_buf()` with `ext_scan = true`. Final completion occurs when `more_event` is false.

Background scan configuration is built by `mwifiex_cmd_802_11_bg_scan_config()`. It serializes enable/action settings, interval/report conditions, probe count, repeat count, RSSI threshold, wildcard SSIDs, channel list, optional delayed start, and vendor IEs. Background scan query responses are parsed through the same legacy scan response path when the command ID is `HostCmd_CMD_802_11_BG_SCAN_QUERY`.

Security compatibility checks run through `mwifiex_check_network_compatibility()`. The code verifies channel/frequency availability, then tests BSS mode and security against no-security, WAPI, static WEP, WPA, WPA2, ad-hoc AES, and dynamic WEP cases. WPA/WPA2 with TKIP but no CCMP can force `bss_desc->disable_11n`.

## Dependencies

- Shared mwifiex headers: `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `11n.h`, and `cfg80211.h`.
- Linux cfg80211/wiphy data structures for bands, channels, scan requests, scheduled scan, BSS cache, scan completion, and channel regulatory flags.
- Firmware TLV and command contracts for scan, extended scan, background scan, channel statistics, TSF timestamps, channel-band lists, wildcard SSIDs, BSSID lists, random MAC, and vendor pass-through IEs.
- mwifiex command infrastructure: `mwifiex_send_cmd()`, scan pending queues, command pending queues, wait queues, and cancellation helpers.
- 11h/CSA handling through `mwifiex_11h_get_csa_closed_channel()` and `priv->csa_chan`.

## Integration Points

- Normal scan command preparation is called by command dispatch using `mwifiex_cmd_802_11_scan()` or `mwifiex_cmd_802_11_scan_ext()`.
- Scan responses call cfg80211 through `cfg80211_inform_bss()`, `cfg80211_put_bss()`, and `cfg80211_scan_done()`.
- Current connection state is updated through `mwifiex_update_curr_bss_params()` and `mwifiex_save_curr_bcn()` when scan results contain the connected BSSID.
- Hidden SSID discovery on passive/radar/no-IR channels feeds a second active scan via `mwifiex_active_scan_req_for_passive_chan()`.
- Vendor-specific IE storage in `priv->vs_ie[]` is serialized by `mwifiex_cmd_append_vsie_tlv()` for scan and background scan masks.
- Background scan state integrates with `priv->sched_scanning` and wowlan network-detection match reporting.

## Risks

- Firmware response parsing is length-sensitive. Corrupt TLV or beacon lengths can desynchronize pointers, so the existing bounds checks around `bytes_left`, TLV lengths, and IE lengths are critical.
- `mwifiex_parse_single_response_buf()` depends on finding a DS parameter channel IE. Missing channel IE causes the BSS to be skipped even if other metadata is valid.
- Scan completion state spans command queues, `adapter->scan_processing`, `priv->scan_request`, `priv->scan_aborting`, and extended-scan events. Changes can easily double-complete or fail to complete cfg80211 scans.
- Hidden-SSID active follow-up changes scan flow after the original scan is otherwise complete; abort and random-MAC handling must preserve that two-stage behavior.
- The maximum scan config allocation assumes fixed upper bounds for channel, rate, and wildcard SSID TLVs. Adding TLVs without updating `MAX_SCAN_CFG_ALLOC` can overflow the staging union.
- Security compatibility logic has legacy behavior, including WEP/TKIP disabling 11n and WPS bypass; tightening it may affect association compatibility.
- Background scan TLV sizing updates `cmd->size` incrementally. Any new TLV must update `tlv_pos` and command size consistently.

## Test and Build Signals

- Built into the main `mwifiex.o` object as `scan.o` when `CONFIG_MWIFIEX` is enabled.
- Compile coverage should include cfg80211, 11n capability filling, firmware command structs, scheduled scan, and optional PM wowlan paths.
- Runtime validation signals include successful unfiltered scans, SSID/BSSID filtered scans, random-MAC scans, passive-channel scans, hidden-SSID active follow-up, extended scans, background/scheduled scans, scan aborts, association compatibility checks, current-BSS beacon preservation, and cfg80211 scan completion with correct aborted status.
