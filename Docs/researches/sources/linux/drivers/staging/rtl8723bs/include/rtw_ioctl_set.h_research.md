# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_ioctl_set.h

## Purpose
Declares higher-level ioctl/setter operations for authentication, WEP, disassociation, scanning, infrastructure mode, SSID/BSSID connection, validation, join, and current-rate query.

## Important APIs/Data Structures
Defines `NDIS_802_11_PMKID_VALUE` and functions `rtw_set_802_11_authentication_mode`, `rtw_set_802_11_add_wep`, `rtw_set_802_11_disassociate`, `rtw_set_802_11_bssid_list_scan`, `rtw_set_802_11_infrastructure_mode`, `rtw_set_802_11_ssid`, `rtw_set_802_11_connect`, `rtw_validate_bssid`, `rtw_validate_ssid`, `rtw_do_join`, and `rtw_get_cur_max_rate`.

## Control Flow
User or cfg80211/WEXT-facing configuration changes call these setters, which validate inputs, update adapter MLME/security state, and submit command objects such as scan, join, disassociate, auth, or key commands.

## Dependencies
Depends on NDIS compatibility enums and structures (`ndis_802_11_authentication_mode`, `ndis_802_11_wep`, `ndis_802_11_ssid`, `ndis_802_11_network_infrastructure`) and `struct adapter`.

## Integration Points
Bridges ioctl/cfg80211-facing code with `rtw_mlme.h`, `rtw_cmd.h`, and `rtw_security.h`.

## Risks
Input validation is security- and stability-sensitive because SSIDs/BSSIDs and WEP data originate outside the driver. Setters must coordinate with ongoing scans/joins and power-save state.

## Test/Build Signals
Runtime signals include successful scan requests, SSID/BSSID connection, disassociation, WEP/auth configuration, and current max-rate reporting.
