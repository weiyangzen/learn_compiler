# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/uap_cmd.c

## Purpose
`uap_cmd.c` translates AP-mode cfg80211 configuration and station-management requests into mwifiex firmware command buffers. It prepares security, HT/VHT, WMM, channel, rate, country, custom IE, BSS start/stop, deauthentication, and add/remove station commands.

## Important APIs/Data Structures
Main APIs include `mwifiex_set_secure_params`, `mwifiex_set_ht_params`, `mwifiex_set_vht_params`, `mwifiex_set_tpc_params`, `mwifiex_set_vht_width`, `mwifiex_set_uap_rates`, `mwifiex_set_sys_config_invalid_data`, `mwifiex_set_wmm_params`, `mwifiex_config_uap_11d`, `mwifiex_uap_prepare_cmd`, `mwifiex_uap_set_channel`, and `mwifiex_config_start_uap`. Important structures include `mwifiex_uap_bss_param`, `cfg80211_ap_settings`, `cfg80211_beacon_data`, `cfg80211_chan_def`, `host_cmd_ds_command`, `host_cmd_ds_sys_config`, `station_parameters`, `mwifiex_sta_info`, many firmware TLV structs, and `mwifiex_sta_node`.

## Control Flow
Configuration starts by initializing invalid/sentinel fields, then cfg80211 inputs populate security, rates, HT/VHT/TPC, WMM, channel, and country data. `mwifiex_uap_bss_param_prepare` appends TLVs for MAC address, SSID, broadcast control, rates, channel/band, beacon/DTIM, RTS/fragment/retry, WPA/WEP security, auth type, encryption protocol, HT capability, WMM, ageout timers, and power constraint. `mwifiex_uap_prepare_cmd` dispatches firmware command construction by command ID. Starting the AP sends sys-config, starts the BSS, then updates MAC control for WEP filtering.

## Dependencies
The file includes `main.h`, `11ac.h`, and `11n.h`. It relies on cfg80211 AP settings, firmware TLV definitions from the mwifiex headers, `mwifiex_send_cmd`, regulatory/domain helpers, TX power table download in station ioctl code, station-list utilities, and 11n/11ac capability helpers.

## Integration Points
cfg80211 AP start/change-beacon/station-management paths feed this command builder through the central command submission layer. uAP event handling consumes station entries created here for host-MLME add-station flows. TX/RX paths use AP capability flags and per-station capabilities set by this file.

## Risks
TLV size accounting is manual and therefore sensitive to struct-size mismatches and pointer increments. Security translation must correctly combine WPA/WPA2, AKM, pairwise, group, and WEP state. Station addition both prepares firmware TLVs and mutates local station state, so firmware failure can leave local entries that need cleanup. The inspected source snapshot shows duplicated text and an unmatched-looking brace near supported rates/add-station code, which is a compile risk.

## Test/Build Signals
Validation should include AP start with open, WEP, WPA, WPA2, SAE/PSK variants; HT/VHT channel widths; WMM IE presence/absence; country IE 11d enable; custom IEs; station add/remove/deauth; and MAC filter update after BSS start. Build diagnostics are especially important for this file due to visible duplicated fragments.
