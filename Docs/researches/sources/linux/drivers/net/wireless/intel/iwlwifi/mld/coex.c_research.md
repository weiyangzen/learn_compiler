# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/coex.c

## Purpose
This file configures Bluetooth coexistence for the MLD firmware path and reacts to BT coexistence profile notifications.

## Important APIs/data structures
Public APIs are `iwl_mld_send_bt_init_conf()` and `iwl_mld_handle_bt_coex_notif()`. It uses firmware `struct iwl_bt_coex_cmd` and `struct iwl_bt_coex_profile_notif`. Driver state touched here is `mld->bt_is_active`.

## Control flow
Initialization sends `BT_CONFIG` with network coexistence mode and enabled MPLUT/high-band retention modules. Notification handling compares the received profile notification against an all-zero structure; zero means BT off, nonzero means active. If active state changed, it updates `mld->bt_is_active` and calls `iwl_mld_emlsr_check_bt()` to reevaluate EMLSR behavior.

## Dependencies
The file depends on firmware coexistence API definitions, MLD core state, host command sending, and MLO/EMLSR logic.

## Integration points
Firmware initialization paths call the init command. Notification dispatch calls the handler on BT coexistence profile updates. MLO logic consumes the resulting BT activity state to decide whether EMLSR can remain active.

## Risks
The zero-structure heuristic treats any nonzero notification byte as BT active; if firmware adds fields that are nonzero when inactive, behavior could change. Coexistence settings are fixed here, so platform-specific policy must be handled elsewhere.

## Test/build signals
Signals include successful `BT_CONFIG` command submission, logs for BT on/off transitions, `mld->bt_is_active` tracking firmware notifications, and EMLSR state changes when BT activity toggles.
