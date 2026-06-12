# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/join.c

## Purpose

`join.c` builds and handles firmware commands for infrastructure association, ad-hoc start/join, and deauthentication. It translates scan descriptors and local security/rate/HT/VHT/WMM/TDLS state into firmware command payloads, then updates driver connection state from firmware responses.

## Important APIs/Data Structures

- Public association/ad-hoc command builders:
  - `mwifiex_cmd_802_11_associate()`
  - `mwifiex_cmd_802_11_ad_hoc_start()`
  - `mwifiex_cmd_802_11_ad_hoc_join()`
- Public response handlers:
  - `mwifiex_ret_802_11_associate()`
  - `mwifiex_ret_802_11_ad_hoc()`
- Public operation entry points:
  - `mwifiex_associate()`
  - `mwifiex_adhoc_start()`
  - `mwifiex_adhoc_join()`
  - `mwifiex_deauthenticate()`
  - `mwifiex_deauthenticate_all()`
  - `mwifiex_band_to_radio_type()`
- Internal TLV helpers:
  - `mwifiex_cmd_append_generic_ie()`
  - `mwifiex_cmd_append_tsf_tlv()`
  - `mwifiex_cmd_append_wps_ie()`
  - `mwifiex_cmd_append_wapi_ie()`
  - `mwifiex_append_rsn_ie_wpa_wpa2()`
- Rate helpers:
  - `mwifiex_get_common_rates()`
  - `mwifiex_setup_rates_from_bssdesc()`
- Core structures: `struct mwifiex_private`, `struct mwifiex_bssdescriptor`, `struct host_cmd_ds_command`, `struct host_cmd_ds_802_11_associate`, `struct ieee_types_assoc_rsp`, `struct host_cmd_ds_802_11_ad_hoc_start`, and `struct host_cmd_ds_802_11_ad_hoc_join`.

## Control Flow

Infrastructure association:

1. `mwifiex_associate()` verifies STA role and station BSS mode, selects BA parameters, clears old association response storage, and sends `HostCmd_CMD_802_11_ASSOCIATE`.
2. `mwifiex_cmd_802_11_associate()` saves `priv->attempted_bss_desc`, fills peer MAC/listen interval/beacon period, then appends SSID, PHY, SS, rates, auth, optional channel, host MLME, RSN/WPA, 11n, 11ac, vendor IE, WMM, WAPI, WPS, generic IE, TSF, and 11h TLVs.
3. It calculates command size and writes filtered capability bits.
4. `mwifiex_ret_802_11_associate()` parses the response, stores a bounded association response copy, handles firmware/IEEE failure statuses, and on success updates `media_connected`, current BSS descriptor, WMM flags, RSSI/NF history, beacon cache, RA list, carrier, queues, WPA port gating, and command wait status.

Ad-hoc start/join:

1. `mwifiex_adhoc_start()`/`mwifiex_adhoc_join()` select BA parameters and send the relevant firmware command.
2. `mwifiex_cmd_802_11_ad_hoc_start()` builds a new IBSS descriptor from requested SSID, channel/band, rates, privacy, channel TLV, vendor IE, optional WPA/HT IEs, and capability bits.
3. `mwifiex_cmd_802_11_ad_hoc_join()` copies a scanned ad-hoc BSS descriptor, handles G protection, rates, privacy, channel TLV, WPA, 11n, vendor IE, and capability bits.
4. `mwifiex_ret_802_11_ad_hoc()` interprets start/join result, updates BSSID/current descriptor and ad-hoc state, turns carrier on, wakes queues, and saves beacon state.

Disconnect:

1. `mwifiex_deauthenticate()` returns early if not connected.
2. Host MLME state and management frame registration are cleared when host MLME is enabled.
3. Station/P2P client modes send deauthentication, ad-hoc sends stop, AP sends UAP BSS stop.
4. `mwifiex_deauthenticate_all()` iterates all private interfaces.

## Dependencies

- Includes `decl.h`, `ioctl.h`, `util.h`, `fw.h`, `main.h`, `wmm.h`, `11n.h`, and `11ac.h`.
- Uses command submission `mwifiex_send_cmd()`, WMM helpers, 11n/11ac TLV helpers, 11h join processing, rate helpers, beacon cache helpers, RA-list helpers, and cfg80211 notifications.
- Uses firmware ABI command/TLV structures and constants from `fw.h`.
- Uses cfg80211 helpers such as `cfg80211_find_ie()` and `cfg80211_ssid_eq()`.
- Uses netdev carrier/queue APIs to expose link state.

## Integration Points

- Scan code populates `struct mwifiex_bssdescriptor`, which is consumed here for rates, channel, security IEs, HT/VHT capability pointers, WMM, TSF, and BSSID.
- Command preparation dispatch outside this file calls the `mwifiex_cmd_802_11_*` builders based on command IDs.
- Command response dispatch calls `mwifiex_ret_802_11_associate()` and `mwifiex_ret_802_11_ad_hoc()`.
- `main.c` queue/carrier helpers are called after successful joins.
- Security code populates `priv->wpa_ie`, `priv->wapi_ie`, `priv->wps_ie`, and `priv->sec_info`.
- WMM and BA setup code consumes updated `priv->curr_bss_params` and connection state.

## Risks

- Command buffer construction is pointer arithmetic over packed variable-length TLVs; every appended length must match available command buffer size.
- `mwifiex_setup_rates_from_bssdesc()` uses `strlen()` on a rate array that is expected to be zero-terminated within `MWIFIEX_SUPPORTED_RATES`; malformed rate arrays could affect size calculation.
- Association response size is computed from firmware `resp->size`; underflow would be dangerous if the response size is smaller than `S_DS_GEN`.
- The code stores `priv->attempted_bss_desc` as a pointer. Lifetime must outlive command response processing.
- Host MLME response parsing has two possible layouts, selected by BSSID comparison; malformed frames can shift parsing.
- WPA/WPA2 RSN IE copying trusts `priv->wpa_ie[1]` after a bounded check but still depends on the buffer being populated correctly.
- Connection state, carrier state, port-open state, and WMM data gating must remain synchronized or packets may flow too early or remain blocked.

## Test/Build Signals

- Build signals: no missing prototypes for 11n/11ac/WMM/11h helpers and no endian/packed warnings.
- Infrastructure tests: open, WEP, WPA/WPA2, SAE with H2E, WPS, WAPI, 11n, 11ac, WMM, host MLME, and multi-band channel TLV cases.
- Failure tests: authentication timeout, association timeout, rejected authentication, no common rates, invalid fixed data rate, and firmware command failure.
- Ad-hoc tests: start on default channel, channel fallback, join scanned IBSS, WPA ad-hoc, HT ad-hoc, duplicate SSID join rejection, and G protection.
- Disconnect tests: station/P2P deauth, ad-hoc stop, AP BSS stop, host MLME unregister, and all-interface deauth.
