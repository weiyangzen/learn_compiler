# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/sta_cmd.c

## Purpose

`sta_cmd.c` constructs firmware host commands for station-oriented mwifiex operation. It translates driver state and caller-provided request data into `struct host_cmd_ds_command` payloads, sets command IDs/actions/sizes, emits TLVs, performs endian conversion, and defines the ordered station initialization command sequence.

The file covers a broad set of firmware commands: MAC control, RSSI/SNMP/log queries, TX rate and power, RF antenna, power-save/host-sleep, scan/association/ad-hoc, key material, 11d/11n/11ac, register and memory access, calibration/config data, TDLS, robust coexistence, GTK rekey offload, SDIO RX aggregation, channel region configuration, and channel info.

## Important APIs and Data Structures

- Module parameters:
  - `drcs` enables multi-channel operation policy when firmware supports it.
  - `disable_auto_ds` disables automatic deep sleep.
- `mwifiex_sta_prepare_cmd()` is the main dispatcher. It validates command support with `mwifiex_is_cmd_supported()`, switches on `HostCmd_CMD_*`, and fills the command buffer through specialized helpers.
- `mwifiex_sta_init_cmd()` sends the firmware initialization command sequence, including function init, calibration/config data, hardware spec read, SDIO aggregation config, TX buffer reconfiguration, power-save setup, DRCS policy, channel region query, rate/power queries, AMSDU aggregation, MAC control, auto deep sleep, 11d, packet aggregation, and 11n configuration.
- Command construction helpers include `mwifiex_cmd_mac_control()`, `mwifiex_cmd_802_11_snmp_mib()`, `mwifiex_cmd_tx_rate_cfg()`, `mwifiex_cmd_tx_power_cfg()`, `mwifiex_cmd_rf_tx_power()`, `mwifiex_cmd_rf_antenna()`, `mwifiex_cmd_802_11_mac_address()`, `mwifiex_cmd_802_11_deauthenticate()`, `mwifiex_cmd_802_11_ad_hoc_stop()`, and many others.
- Security helpers include `mwifiex_set_keyparamset_wep()`, `mwifiex_set_aes_key_v2()`, `mwifiex_cmd_802_11_key_material_v1()`, `mwifiex_cmd_802_11_key_material_v2()`, and the wrapper that selects V1 or V2 based on `adapter->key_api_major_ver`.
- Configuration helpers include `mwifiex_parse_cal_cfg()`, `mwifiex_dnld_dt_cfgdata()`, `mwifiex_send_rgpower_table()`, and `mwifiex_cmd_cfg_data()`.
- Data structures are mostly firmware ABI payloads under `cmd->params`, including `host_cmd_ds_*` command structures and mwifiex TLVs such as rate scope, rate drop control, key parameter sets, power groups, robust coexistence TLV, GTK rekey params, and channel-band TLVs.

## Control Flow

The normal command build path enters `mwifiex_sta_prepare_cmd(priv, cmd_no, cmd_action, cmd_oid, data_buf, cmd_buf)`. The function first checks firmware support and returns `-EOPNOTSUPP` if the command is advertised as unsupported. It then uses a large `switch` keyed by `cmd_no`. Most cases delegate to a helper that fills `cmd_ptr->command`, `cmd_ptr->size`, and `cmd_ptr->params`; simpler cases fill those fields inline.

For SET/GET style commands, helpers copy action values into little-endian firmware fields and adjust command size based on payload/TLV length. For variable TLV commands, helpers place TLVs immediately after fixed command structures with pointer arithmetic and append length using `le16_unaligned_add_cpu()` or direct `cmd->size` calculation.

Security command flow branches heavily by API version and key type. V2 key material builds `TLV_TYPE_KEY_PARAM_V2` and supports WEP, WAPI, AES, TKIP, CMAC IGTK, default IGTK index, pairwise/group flags, and remove/get actions. V1 key material uses older `mwifiex_ie_type_key_param_set` layouts, supports WEP table population when `enc_key` is absent, and adds MAC-address TLVs for pairwise keys where needed.

Calibration/config flow starts during station init. Device-tree properties with a configured prefix are discovered by `mwifiex_dnld_dt_cfgdata()` and sent as `HostCmd_CMD_CFG_DATA`. File-backed calibration data is parsed from ASCII hex by `mwifiex_parse_cal_cfg()` and wrapped in `host_cmd_ds_802_11_cfg_data`. Regulatory power table text is parsed by `mwifiex_send_rgpower_table()` into raw host commands enclosed by braces.

Initialization flow in `mwifiex_sta_init_cmd()` is ordered. First-interface setup may send PCIE host spec, function init, calibration data, hardware spec read, SDIO single-port RX aggregation config, TX buffer reconfiguration, station power-save setup, optional DRCS policy, and channel region query. All station instances then query rate and TX power, enable AMSDU aggregation, send MAC control late in the sequence, optionally enable auto deep sleep, enable 11d for non-UAP roles, optionally enable bus packet aggregation, and finally configure 11n transmit capabilities.

## Dependencies

This file depends on mwifiex internal headers `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, `11n.h`, and `11ac.h`. It uses firmware command constants, TLV types, endian helpers, security constants, BSS role helpers, debug macros, and send-command infrastructure from those headers and related source files.

It depends on Linux networking and cfg80211 concepts via interface types (`NL80211_IFTYPE_*`), key lengths (`WLAN_KEY_LEN_*`), device-tree APIs under `CONFIG_OF`, firmware blobs for calibration data, and common kernel parsing/allocation helpers such as `kstrtou8()`, `kmemdup()`, and `kzalloc_obj()`.

The command builders depend on exact firmware ABI layouts in `struct host_cmd_ds_command` and nested `host_cmd_ds_*` structures. Sizes, endian conversion, and TLV ordering must match firmware expectations.

## Integration Points

- The command queue/core calls `mwifiex_sta_prepare_cmd()` to populate command buffers before transport-specific submission.
- `mwifiex_sta_init_cmd()` is called by firmware/interface initialization to bring a station or UAP-capable interface into operational state.
- `sdio.c` indirectly consumes commands built here by transmitting `MWIFIEX_TYPE_CMD` buffers through `mwifiex_sdio_host_to_card()`.
- `sta_cmdresp.c` is the paired response side. Every command that expects state updates should have a matching response case or intentionally no-op response handling.
- Device tree and firmware file calibration integrate through `adapter->dt_node`, `adapter->cal_data`, and `HostCmd_CMD_CFG_DATA`.
- Power-save commands integrate with suspend/resume and host-sleep state in the adapter.
- Security commands integrate with cfg80211 key setup and update `priv->sec_info`, `priv->wpa_is_gtk_set`, WEP state, WAPI state, and stored AES key material through responses.

## Risks

- Command sizes are manually calculated across many variable-length layouts. Any incorrect `cmd->size`, TLV length, or pointer offset can make firmware reject a command or parse adjacent memory.
- Many helpers assume `data_buf` points to the expected type for the selected command. Mismatched callers can produce invalid commands or kernel memory reads.
- Key material handling is complex and security-sensitive. Incorrect flags for multicast/unicast/default keys, IGTK, WAPI, or pairwise MAC addresses can break association or weaken traffic handling.
- `mwifiex_parse_cal_cfg()` assumes hex byte text and advances by two characters for hex digits. Malformed calibration data can produce surprising byte streams even if bounded by the command buffer.
- `mwifiex_send_rgpower_table()` parses a textual hostcmd grammar into raw command bytes. Syntax, size, and token errors are checked, but semantic command validity is left to firmware.
- Initialization order matters. The comment and code require MAC control late in init, while power-save, TX buffer size, aggregation, and 11d setup depend on prior hardware spec/capability discovery.
- Feature gating relies on firmware capability bits and adapter fields such as `fw_api_ver`, `key_api_major_ver`, `iface_type`, and `fw_cap_info`. Incorrect capability detection can select the wrong command format.

## Test and Build Signals

- Build signals: all command helpers must compile against current `host_cmd_ds_command` layouts and TLV definitions; command-size expressions should remain type-correct after firmware ABI changes.
- Command queue signals: unsupported commands should return `-EOPNOTSUPP`; unknown commands should log `PREP_CMD` and return failure.
- Initialization signals: a successful first station init should complete function init, hardware spec read, TX buffer reconfiguration, rate/power queries, MAC control, and final 11n config without aborting.
- SDIO-specific signals: when SDIO single-port RX aggregation is supported and not disabled, `HostCmd_CMD_SDIO_SP_RX_AGGR_CFG` should be sent and failure should disable `adapter->sdio_rx_aggr_enable`.
- Security signals: WEP, TKIP, CCMP, WAPI, IGTK, key removal, and key query paths should be exercised against firmware versions using both key API major versions where supported.
- Calibration signals: device-tree `marvell,caldata*` properties and file-backed calibration data should generate bounded `CFG_DATA` commands; invalid regulatory power table syntax should return errors before sending.
- Power-management signals: `disable_auto_ds`, station/UAP role, and DRCS module parameter combinations should produce the expected command sequence.
