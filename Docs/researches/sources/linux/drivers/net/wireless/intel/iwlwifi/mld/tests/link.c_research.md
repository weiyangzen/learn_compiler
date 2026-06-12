# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tests/link.c

## Purpose
`tests/link.c` is a KUnit suite for missed-beacon handling in MLD link code. It verifies when missed-beacon notifications should trigger mac80211 connection loss for a non-MLO station association.

## Important APIs/Data Structures
`missed_beacon_cases[]` defines firmware notification inputs, optional EMLSR mode, and expected disconnection state. The test builds `struct iwl_missed_beacons_notif` packets and calls `iwl_mld_handle_missed_beacon_notif()`. A static stub replaces `ieee80211_connection_loss()` with a simple mutation of `vif->cfg.assoc`.

## Control Flow
For each case, the test creates either a non-MLO association or an EMLSR fixture, fills the firmware link ID for non-MLO, locks the wiphy, invokes the notification handler, unlocks, and asserts whether the VIF is still associated. The current table contains non-EMLSR cases and leaves EMLSR coverage as TODO.

## Dependencies
It depends on KUnit static stubs, `utils.h`, `mld.h`, `link.h`, `iface.h`, and firmware MAC configuration notification definitions.

## Integration Points
The suite targets firmware-to-mac80211 link health integration. It ensures missed beacon thresholds do not report connection loss unless the firmware reports sustained loss since last RX.

## Risks
The EMLSR path is not yet covered despite fixture code being present. The fake connection-loss behavior only flips association state and does not validate wider mac80211 side effects. Threshold assumptions are embedded in the expected cases.

## Test/Build Signals
The suite registers as `iwlmld-link` and is built into the KUnit module. Passing cases indicate non-MLO missed-beacon disconnect gating works for the covered notifications.
