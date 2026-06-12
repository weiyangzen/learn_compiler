# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/iface.c

## Purpose
This file manages MLD virtual interfaces as firmware MAC contexts. It initializes and cleans per-VIF private state, translates mac80211 interface types to firmware MAC types, sends `MAC_CONFIG_CMD`, handles interface add/remove/associate flows, and processes selected MAC-related notifications.

## Important APIs/data structures
- `iwl_mld_add_vif()`, `iwl_mld_rm_vif()`, and `iwl_mld_mac_fw_action()` are the main VIF/MAC context APIs.
- `iwl_mld_cleanup_vif()` resets restart-sensitive VIF state and frees internal stations.
- `struct iwl_mac_config_cmd` is filled by common and interface-type-specific helpers.
- `iwl_mld_get_fw_bss_vifs_ids()` and `iwl_mld_get_bss_vif()` map active station VIFs to firmware IDs.

## Control flow
Adding a VIF initializes `struct iwl_mld_vif`, allocates a firmware MAC ID unless the type is NAN, and sends an ADD `MAC_CONFIG_CMD`. Modification goes through `iwl_mld_mac_fw_action()`, which fills common fields, WiFi generation support, ACK policy, filters, TWT policy, P2P discovery flags, or AP/IBSS filters based on interface type. Removal sends REMOVE, clears `fw_id_to_vif`, and cancels notifications tied to that VIF ID.

## Dependencies
The file depends on mac80211/cfg80211 VIF state, firmware context/MAC/datapath/time-event APIs, MLO helpers, key cleanup, low-latency and EMLSR workers, and `hcmd.h`.

## Integration points
`mac80211.c` calls these helpers from add/remove/change interface, association, and BSS change paths. `key.c` and `link.c` use `iwl_mld_vif_from_mac80211()` and VIF state. Firmware notifications update probe response data, UAPSD warnings, and CCA workaround state.

## Risks
MAC command length depends on firmware command version, with NAN rejected for older versions. Notification handlers are not fully MLD-ready in places, especially probe response data and UAPSD paths that reject MLD VIFs. The 2.4 GHz 40 MHz CCA workaround mutates advertised band capabilities and must be reset on real disconnect.

## Test/build signals
Useful signals include successful interface add/remove for STA, AP, monitor, P2P device, IBSS, and NAN; lockdep-clean MAC command paths; valid probe response NoA length handling; and reconnect behavior after datapath monitor CCA notifications.
