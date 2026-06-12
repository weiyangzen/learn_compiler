# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/link.c

## Purpose
This file manages MLD link firmware contexts. It allocates link firmware IDs, sends `LINK_CONFIG_CMD` add/modify/remove actions, activates and deactivates links, maps mac80211 BSS/link changes into firmware fields, handles missed beacon and beacon filter notifications, and computes link quality grades.

## Important APIs/data structures
- `iwl_mld_add_link()`, `iwl_mld_remove_link()`, `iwl_mld_activate_link()`, and `iwl_mld_deactivate_link()` implement link lifecycle.
- `iwl_mld_change_link_in_fw()` fills and sends MODIFY `LINK_CONFIG_CMD`.
- `iwl_mld_link_set_associated()` updates link firmware state after association.
- `iwl_mld_handle_missed_beacon_notif()` and `iwl_mld_handle_beacon_filter_notif()` process firmware notifications.
- Link-grade helpers use `rssi_to_grade_map`, channel load, subchannel count, and puncturing.

## Control flow
Add link initializes internal STAs, allocates a firmware link ID, assigns the VIF link pointer, and sends ADD. Modify builds a command from channel context, PHY ID, link address, active state, basic rates, protection flags, QoS/EDCA, beacon interval, HE fields, BSS color, puncturing-related flags, and nontransmitted BSSID data. Activation flips `active`, sends active modify, and records activation time. Deactivation cancels session protection, clears probe response data, sends inactive modify, and cancels link notifications.

## Dependencies
The file depends on MLD constants, iface, MLO, PHY, host-command helpers, firmware RS/TXQ/MAC/context/debug APIs, and mac80211 channel/BSS structures.

## Integration points
`mac80211.c` calls link lifecycle from interface, MLO link, channel context, BSS change, and association flows. `iface.c` and `key.c` access link state. Notification routing in MLD dispatch calls missed beacon and beacon filter handlers.

## Risks
Link modification assumes active links have channel contexts when rate/PHY data is needed. MLO and EMLSR missed-beacon logic can trigger scans, connection loss, or EMLSR exit based on thresholds. Link grade depends on beacon RSSI and QBSS load elements, with defaults when information is absent. Silent deactivation is stateful and must be cleared.

## Test/build signals
KUnit-exported helpers include missed beacon handling and link grade. Runtime signals include successful LINK_CONFIG_CMD actions, correct active link count transitions, valid missed beacon behavior, no invalid link ID warnings, and sensible link selection grades across bands and channel widths.
