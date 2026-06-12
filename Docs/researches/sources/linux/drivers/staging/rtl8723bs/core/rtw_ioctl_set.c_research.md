# Research: sources/linux/drivers/staging/rtl8723bs/core/rtw_ioctl_set.c

## Purpose

`rtw_ioctl_set.c` implements NDIS-style set operations for connection management, scanning, authentication, WEP keys, infrastructure mode, and current-rate reporting. It is a policy and state gate between external wireless configuration requests and the driver's MLME/command machinery.

## Important APIs and Data Structures

- Validation helpers: `rtw_validate_bssid` rejects zero, broadcast, and multicast addresses; `rtw_validate_ssid` enforces the 32-byte SSID limit.
- Connection helpers: `rtw_do_join`, `rtw_set_802_11_ssid`, and `rtw_set_802_11_connect`.
- Mode and disconnect helpers: `rtw_set_802_11_infrastructure_mode` and `rtw_set_802_11_disassociate`.
- Scan helper: `rtw_set_802_11_bssid_list_scan`.
- Security helpers: `rtw_set_802_11_authentication_mode` and `rtw_set_802_11_add_wep`.
- Rate helper: `rtw_get_cur_max_rate`.
- Central data structures are `struct adapter`, `struct mlme_priv`, `struct wlan_network`, `struct ndis_802_11_ssid`, `struct ndis_802_11_wep`, and `struct security_priv`.

## Control Flow

`rtw_do_join` assumes the MLME lock is already held. It marks `_FW_UNDER_LINKING`, initializes scan cursor state, and decides whether to join from the scanned queue, start a site survey, or create an IBSS. Empty or nonmatching scan results trigger a scan when traffic is not busy or roaming is active. In IBSS mode, failure to find a peer can update the registry network, generate a random IBSS BSSID, transition to ad-hoc master, and enqueue create-BSS.

`rtw_set_802_11_ssid` validates hardware readiness and MLME state, handles existing links or IBSS master state, applies TKIP countermeasure checks, validates and stores the target SSID, records that association is not BSSID-specific, and either defers join until scan completion or calls `rtw_do_join`.

`rtw_set_802_11_connect` accepts SSID and/or BSSID, validates each, rejects calls where neither is usable, stores association targets, sets `assoc_by_bssid` when appropriate, and follows the same scan-deferral or join path.

`rtw_set_802_11_infrastructure_mode` handles transitions between station, IBSS, and AP modes. It stops AP mode when leaving AP, disconnects and frees association resources when needed, updates `cur_network.infrastructure_mode`, clears firmware state, sets the new mode state, and starts AP mode for `Ndis802_11APMode`.

`rtw_set_802_11_bssid_list_scan` rejects scans before hardware initialization, ignores scans while scanning/linking or during busy traffic, respects scan-deny state, and otherwise enqueues a site-survey command under MLME lock.

Authentication and WEP setters update `security_priv` and enqueue corresponding command-layer operations. `rtw_get_cur_max_rate` derives the current maximum rate from station HT MCS state or legacy supported rates.

## Dependencies

- Includes `drv_types.h`.
- Calls command-layer APIs such as `rtw_sitesurvey_cmd`, `rtw_createbss_cmd`, `rtw_disassoc_cmd`, `rtw_lps_ctrl_wk_cmd`, `rtw_free_assoc_resources_cmd`, `rtw_set_auth`, and `rtw_set_key`.
- Calls MLME helpers such as `rtw_select_and_join_from_scanned_queue`, `rtw_update_registrypriv_dev_network`, `rtw_generate_random_ibss`, `rtw_indicate_disconnect`, `rtw_is_same_ibss`, `rtw_to_roam`, `rtw_is_scan_deny`, and firmware-state helpers.
- Uses station/rate helpers `rtw_get_stainfo`, `query_ra_short_GI`, `is_supported_ht`, and `rtw_mcs_rate`.
- Integrates with AP mode via `start_ap_mode` and `stop_ap_mode`.

## Integration Points

- External cfg80211/wireless-extension operations enter this layer to request scans, connects, mode changes, disassociation, auth mode, and WEP keys.
- This file is the primary caller-facing entry to the MLME join state machine in `rtw_mlme.c`.
- Command construction in `rtw_cmd.c` performs the actual serialized firmware/MLME-extension work requested here.
- Security state written here influences join IE restructuring, key programming, desired-network filtering, and maximum-rate handling.
- Power management is touched when joining, scanning, disconnecting, or waking after disassociation.

## Risks

- Many paths require `pmlmepriv->lock` discipline. `rtw_do_join` explicitly expects the caller to hold it, and misuse can race scan queue or firmware-state updates.
- Scans are suppressed under busy traffic unless roaming is active, which can surprise callers that expect immediate scan attempts.
- SSID matching treats a zero first byte as no SSID filter in join-candidate logic elsewhere; hidden or binary SSIDs need careful handling.
- Mode transitions clear broad firmware-state bits and can issue asynchronous disconnect commands, so upper-layer state can briefly diverge until callbacks run.
- WEP key setup copies `wep->key_length` bytes after selecting only known 5/13-byte algorithms; unexpected lengths set no privacy but still copy the provided length into the default key array, relying on caller-provided structure validity.
- `rtw_get_cur_max_rate` returns zero for missing station state even when link state says connected, so callers must tolerate transient zero rates.

## Test and Build Signals

- Build coverage should catch enum, structure, and command-helper prototype drift.
- Connection tests should cover SSID-only, BSSID-only, SSID+BSSID, hidden SSID, empty scan queue, scan-then-join, and IBSS creation.
- Mode tests should exercise station-to-AP, AP-to-station, station-to-IBSS, and disconnect transitions.
- Security tests should include Open, WEP40, WEP104, WPA/WPA2 authentication mode changes, and TKIP countermeasure rejection.
- Runtime signals include correct cfg80211 scan completion, connect/disconnect indications, association timer behavior, and sane max-rate reporting for HT and legacy links.
