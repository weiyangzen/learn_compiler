# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/key.c

## Purpose
This file translates mac80211 key operations into MLD firmware `SEC_KEY_CMD` add, remove, and modify commands. It computes key flags, target station masks, tracks firmware-limited IGTK state, tracks BIGTK pointers for beacon protection, and updates pairwise keys when station masks change.

## Important APIs/data structures
- `iwl_mld_add_key()` and `iwl_mld_remove_key()` are the main firmware key install/remove APIs.
- `iwl_mld_remove_ap_keys()` removes AP group keys tied to a link.
- `iwl_mld_update_sta_keys()` modifies pairwise keys from an old station mask to a new one.
- `iwl_mld_track_bigtk()` and `iwl_mld_beacon_protection_enabled()` manage BIGTK tracking.
- Internal helpers compute `IWL_SEC_KEY_FLAG_*` and station masks from VIF/STA/link context.

## Control flow
Adding a key computes flags and a station mask, handles IGTK capacity and replacement, sends ADD `SEC_KEY_CMD`, tracks the active IGTK, increments `mld->num_igtks`, and marks `key->hw_key_idx` valid. Removing reverses IGTK tracking, sends REMOVE `SEC_KEY_CMD`, and invalidates `hw_key_idx`. Pairwise station updates iterate mac80211 keys and send MODIFY commands for matching pairwise keys.

## Dependencies
The file depends on mac80211 key structures, MLD VIF/link/STA helpers, firmware datapath key API, and `hcmd.h`. It uses station ID masks from STA code and AP bcast/mcast internal station IDs from link state.

## Integration points
`mac80211.c` calls these helpers from `.set_key`, AP early-key replay, and station/link update paths. `iface.c` uses `iwl_mld_cleanup_keys_iter()` during restart cleanup. `link.h` stores IGTK/BIGTK pointers consumed here.

## Risks
Station mask selection varies by AP versus station mode, pairwise versus group key, and link-specific versus whole-STA key. AP group keys require bcast/mcast internal STAs to exist. Firmware supports fewer concurrent IGTKs than mac80211 can model. Wowlan resume skips firmware key operations because firmware state was already updated.

## Test/build signals
Exercise CCMP, GCMP, GCMP-256, CMAC, GMAC, and TKIP install/remove. Important runtime signals are valid `hw_key_idx` transitions, no zero `sta_mask` warnings, correct AP group key routing to bcast/mcast STAs, and beacon protection reflecting BIGTK state.
