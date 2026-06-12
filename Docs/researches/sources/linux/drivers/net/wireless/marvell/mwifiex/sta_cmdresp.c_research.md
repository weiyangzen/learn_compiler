# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sta_cmdresp.c

## Purpose

`sta_cmdresp.c` handles firmware command responses for station-oriented mwifiex commands. It validates success/failure, decodes little-endian firmware payloads, updates driver state, copies response data back to waiting callers, manages command-specific side effects, and dispatches responses through a large `HostCmd_CMD_*` switch.

This file is the response-side counterpart to `sta_cmd.c`. Where `sta_cmd.c` builds firmware requests, `sta_cmdresp.c` converts successful replies and error results into adapter/private state changes visible to cfg80211, netdev, power management, scanning, security, aggregation, and regulatory code.

## Important APIs and Data Structures

- `mwifiex_process_sta_cmdresp()` is the main dispatcher. It checks `resp->result`, calls `mwifiex_process_cmdresp_error()` on failure, and switches on `cmdresp_no` for successful replies.
- `mwifiex_process_cmdresp_error()` logs command errors, updates wait-queue status, applies command-specific cleanup for power-save and scan failures, recycles the current command node, and clears `adapter->curr_cmd`.
- Response handlers update station state for RSSI (`mwifiex_ret_802_11_rssi_info()`), SNMP MIB (`mwifiex_ret_802_11_snmp_mib()`), statistics (`mwifiex_ret_get_log()`), rate config (`mwifiex_ret_tx_rate_cfg()`), TX power (`mwifiex_ret_tx_power_cfg()`, `mwifiex_ret_rf_tx_power()`), antenna config (`mwifiex_ret_rf_antenna()`), MAC address, multicast addresses, TX rate query, deauth/ad-hoc stop, key material, 11d domain info, version extension, register/memory access, TDLS, event subscription, UAP station list, config data, SDIO RX aggregation, robust coexistence, channel region config, packet aggregation control, and channel info.
- Security response handlers include `mwifiex_ret_802_11_key_material_v1()`, `mwifiex_ret_802_11_key_material_v2()`, and the wrapper `mwifiex_ret_802_11_key_material()`.
- Regulatory response handling includes `mwifiex_create_custom_regdomain()` and `mwifiex_ret_chan_region_cfg()`, which translate firmware channel attributes into an `ieee80211_regdomain`.
- Aggregation response handlers include `mwifiex_ret_sdio_rx_aggr_cfg()` and `mwifiex_ret_pkt_aggr_ctrl()`.

## Control Flow

Command response processing enters `mwifiex_process_sta_cmdresp(priv, cmdresp_no, resp)`. The function reads the waiting command's `data_buf` from `adapter->curr_cmd`, rejects non-OK firmware results via `mwifiex_process_cmdresp_error()`, and then dispatches successful responses.

For direct state replies, handlers decode firmware fields with `le16_to_cpu()` and `le32_to_cpu()` and update `priv` or `adapter`. Examples include RSSI/NF averages, TX rate/rate index, TX power levels, antenna modes, MAC address, and SDIO RX aggregation block size.

For commands with caller output buffers, the dispatcher passes `adapter->curr_cmd->data_buf` into handlers. SNMP, log/statistics, version extension, register/memory access, robust coexistence, wakeup reason, and channel info can copy decoded data back to the caller's storage.

For security responses, V1 and V2 handlers validate reported key length, mark GTK installation by setting `priv->wpa_is_gtk_set`, clear scan blocking, open the port, and cache AES key material for later use. V2 only copies AES key material when the returned key type is AES.

For scan responses, the dispatcher calls scan response helpers and clears `adapter->curr_cmd->wait_q_enabled`; for background scan query it additionally notifies cfg80211 scheduled scan results. Error responses for scan commands call `mwifiex_cancel_scan()`.

For TX buffer reconfiguration responses, the dispatcher treats `0xffff` as a special USB multi-channel resync case, otherwise aligns the firmware-provided buffer size to `MWIFIEX_SDIO_BLOCK_SIZE`, updates current TX buffer size, and invokes `adapter->if_ops.update_mp_end_port()` when present.

For channel region configuration, `mwifiex_ret_chan_region_cfg()` walks TLVs after the fixed response, looks for `TLV_TYPE_CHAN_ATTR_CFG`, and creates a custom regulatory domain by grouping adjacent enabled channels with matching flags and bandwidth.

## Dependencies

This file depends on mwifiex internal headers `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, `11n.h`, and `11ac.h`. It uses command constants, TLV layouts, firmware ABI structures, private/adapter state, debug helpers, scan helpers, 11n/11ac helpers, WMM helpers, and interface callbacks.

It depends on cfg80211 and wireless regulatory APIs through `cfg80211_sched_scan_results()`, `ieee80211_channel_to_frequency()`, `struct ieee80211_regdomain`, regulatory rule flags, and nl80211 band/rule constants.

It depends on Linux endian and allocation helpers for parsing firmware-owned little-endian payloads and allocating flexible regulatory domains.

## Integration Points

- Command queue integration occurs through `adapter->curr_cmd`, `curr_cmd->data_buf`, `curr_cmd->resp_skb`, `wait_q_enabled`, command recycling, and command wait status.
- `sta_cmd.c` is the producer of command formats that this file decodes.
- `sdio.c` and other bus backends deliver command response skbs into common command processing, which then reaches this dispatcher.
- cfg80211 integration includes scheduled scan notifications and regulatory domain construction.
- Power management integrates through PS mode and host-sleep response handlers.
- Transport integration appears in TX buffer reconfiguration, SDIO RX aggregation response, and optional `if_ops.update_mp_end_port()`.
- Security integration updates WPA/WAPI/key state used by association, port-open decisions, scanning, and later key operations.

## Risks

- `mwifiex_process_sta_cmdresp()` assumes `adapter->curr_cmd` is valid and uses its `data_buf`. Transport or command-core changes that allow unsolicited responses through this path need additional guards.
- Response parsing is highly dependent on firmware-provided `resp->size` and TLV lengths. Some handlers validate lengths, but malformed or short responses in less-checked handlers can still be risky if firmware ABI changes.
- Error handling clears `adapter->curr_cmd` and recycles the command node. Any caller waiting on a command must receive the correct status and avoid using stale command state.
- Key response handlers copy key material back into driver storage. They validate key length against destination size, but correctness also depends on key type and API version matching the command that was sent.
- Regulatory-domain creation groups channels by flags and spacing. Incorrect firmware channel attributes or unanticipated bands can produce an incomplete or overly permissive custom regdomain.
- TX buffer reconfiguration aligns sizes to SDIO block size even though the response path is common across interface types; transport-specific assumptions must stay valid.
- Several command responses intentionally no-op. If a command later requires driver-visible state updates, adding only the command builder without response handling can produce silent behavioral gaps.

## Test and Build Signals

- Build signals: dispatcher cases must match available `HostCmd_CMD_*` constants and response structures; regulatory code must compile with cfg80211 APIs.
- Error-path signals: forced firmware command failures should set wait status, cancel scans for scan commands, avoid retrying ad-hoc station power-save entry, recycle the command, and clear `adapter->curr_cmd`.
- Scan signals: foreground scan responses should clear command wait state; background scan query responses should notify scheduled scan results.
- Security signals: GTK set responses should open the port, clear scan blocking, and cache AES material only when lengths and key types are valid.
- TX buffer/aggregation signals: reconfigure-TX-buffer responses should align sizes and update multi-port end port; SDIO RX aggregation responses should update `adapter->sdio_rx_aggr_enable` and `adapter->sdio_rx_block_size`.
- Regulatory signals: channel region GET responses with `TLV_TYPE_CHAN_ATTR_CFG` should create a bounded regdomain or safely reject invalid channel counts.
- Version-extension signals: the special bad hardware revision string should trigger an auto-deep-sleep disable command when `MWIFIEX_IS_REQUESTING_FW_VEREXT` is set.
