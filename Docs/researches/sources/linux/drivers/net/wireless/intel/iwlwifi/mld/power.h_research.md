# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/power.h

## Purpose
This header declares the MLD power-management API used by interface, suspend, association, and regulatory paths.

## Important APIs/Data Structures
- Device power: `iwl_mld_update_device_power()`.
- Beacon filtering: `iwl_mld_enable_beacon_filter()` and `iwl_mld_disable_beacon_filter()`.
- MAC power: `iwl_mld_update_mac_power()`.
- 6 GHz AP/TPE constraints: `iwl_mld_send_ap_tx_power_constraint_cmd()`.
- Per-link TX power: `iwl_mld_set_tx_power()`.

## Control Flow
Callers select the appropriate helper when device sleep state, VIF power-save state, beacon filter state, TPE constraints, or transmit power changes. The implementation serializes these into firmware commands.

## Dependencies
The header includes mac80211 and `mld.h`, and names `struct ieee80211_vif`, `struct ieee80211_bss_conf`, and `struct iwl_mld`.

## Integration Points
This is the public contract for power.c and is expected to be consumed by MLD interface lifecycle, suspend/resume, link configuration, and regulatory code.

## Risks
The API exposes raw mac80211 pointers; callers must ensure the VIF/link lifetime and wiphy locking match the implementation assumptions.

## Test/Build Signals
Compilation catches signature mismatches between power users and implementation. Runtime coverage is command-response based in the implementation.
