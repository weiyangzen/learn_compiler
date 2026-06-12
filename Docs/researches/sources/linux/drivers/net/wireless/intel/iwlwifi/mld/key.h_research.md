# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/key.h

## Purpose
This header declares MLD key-management APIs and provides the small restart cleanup iterator used to mark mac80211 keys as no longer installed in hardware.

## Important APIs/data structures
- `iwl_mld_add_key()` and `iwl_mld_remove_key()` install and remove firmware keys.
- `iwl_mld_remove_ap_keys()` removes AP-side keys for a link.
- `iwl_mld_update_sta_keys()` updates key station masks after station/link changes.
- `iwl_mld_cleanup_keys_iter()` sets `key->hw_key_idx` to `STA_KEY_IDX_INVALID`.
- `iwl_mld_track_bigtk()` and `iwl_mld_beacon_protection_enabled()` expose BIGTK tracking.

## Control flow
The header itself only declares operations. The inline cleanup iterator is intended for `ieee80211_iter_keys()` during restart cleanup, where firmware state is gone and mac80211 keys must be marked as not present in hardware.

## Dependencies
It includes `mld.h`, mac80211, and firmware STA API definitions for station/key types and `STA_KEY_IDX_INVALID`.

## Integration points
`iface.c` uses the cleanup iterator during VIF cleanup. `mac80211.c` uses the add/remove/update/tracking APIs from key callbacks and station/link transitions. `link.c` and beacon handling can query beacon protection state through this header.

## Risks
The cleanup iterator only updates mac80211 metadata; it does not send firmware commands. It must therefore only be used when firmware key state is already invalid or being rebuilt. Callers are responsible for supplying the correct VIF, STA, and link context.

## Test/build signals
Compile-time users should include this header instead of duplicating prototypes. Restart testing should verify keys are marked invalid and later reinstalled through normal `.set_key` or reconfiguration flows.
