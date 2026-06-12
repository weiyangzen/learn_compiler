# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mvm/mld-key.c

## Purpose

This file implements the MLD security-key command path for the iwlwifi MVM driver. It maps mac80211 key configuration objects to firmware `SEC_KEY_CMD` add/remove requests, including station-mask selection, cipher flag selection, key material layout, WEP double programming, IGTK tracking, PASN deletion, and AP-key cleanup for station-mode links.

The code is used when firmware exposes the newer security-key command version and is called from the shared mac80211 key path in `mac80211.c`.

## Important APIs and Data Structures

- `iwl_mvm_sec_key_add()`: public add path. It computes station mask and flags, handles replacement of per-link IGTK references, sends the key to firmware, records `mvm_link->igtk`, and marks `keyconf->hw_key_idx` as valid.
- `iwl_mvm_sec_key_del()`: public delete path wrapping `_iwl_mvm_sec_key_del()` with synchronous command flags.
- `iwl_mvm_sec_key_del_pasn()`: removes a PASN key from a caller-provided station mask, forcing the MFP flag.
- `iwl_mvm_sec_key_remove_ap()`: iterates mac80211 keys and asynchronously removes AP/group keys for a station-mode link when the AP station is being removed.
- `iwl_mvm_get_sec_flags()`: translates mac80211 cipher, pairwise/group state, MFP, and SPP A-MSDU attributes to firmware `IWL_SEC_KEY_FLAG_*` bits.
- `iwl_mvm_get_sec_sta_mask()`: selects the firmware station id mask for the key based on interface type, key index, pairwise/group status, key link id, AP/STA mode, and available link state.
- `struct iwl_sec_key_cmd`: firmware add/remove command payload sent through `WIDE_ID(DATA_PATH_GROUP, SEC_KEY_CMD)`.

## Control Flow

Key addition starts with `iwl_mvm_sec_key_add()`. It calls `iwl_mvm_get_sec_sta_mask()` to decide which station records the key applies to, and `iwl_mvm_get_sec_flags()` to encode the cipher and key purpose. For IGTK indexes 4 and 5, it resolves the target link, removes any existing tracked IGTK through `iwl_mvm_sec_key_del()`, and only then sends the new key. On success it stores the IGTK pointer in the link and sets `hw_key_idx` to `0` as a valid sentinel.

`iwl_mvm_mld_send_key()` builds an add command. It validates key length against the firmware key buffer, applies the WEP key offset for WEP40/WEP104, copies TKIP MIC subkeys when needed, and sends `SEC_KEY_CMD`. WEP is special: the same key must be uploaded once as multicast and once as unicast by toggling `IWL_SEC_KEY_FLAG_MCAST_KEY`; if the second upload fails, the first is removed.

Deletion enters `_iwl_mvm_sec_key_del()`. It recomputes the station mask and flags, validates a nonzero mask, clears tracked IGTK state if the key matches the link's current `igtk`, then sends a firmware remove command. WEP deletion mirrors WEP addition by deleting both multicast and unicast variants.

AP key removal uses `iwl_mvm_sec_key_remove_ap()`, which first verifies the interface is station mode with a valid AP station id and that `SEC_KEY_CMD` exists. It calls `ieee80211_iter_keys()` with `iwl_mvm_sec_key_remove_ap_iter()`, which skips station-specific keys, invalid hardware keys, and keys for other links, then asynchronously removes matching group keys and marks them invalid.

## Dependencies

The file includes Linux kernel/mac80211 headers plus `mvm.h`, `fw/api/context.h`, and `fw/api/datapath.h`. It depends on mac80211 key objects (`struct ieee80211_key_conf`), VIF/STA/link private MVM structures, firmware command lookup and send helpers, cipher constants, MFP/SPP key flags, RCU-protected link pointers, and `iwl_mvm_sta_fw_id_mask()` from the MLD station code.

## Integration Points

- Called from the shared `__iwl_mvm_mac_set_key()` path when `SEC_KEY_CMD` is available.
- Uses MLD link state from `mvmvif->link[]`, `mvmvif->deflink`, `link_info->ap_sta_id`, `bcast_sta.sta_id`, and `mcast_sta.sta_id`.
- Cooperates with MLD station id mapping through `iwl_mvm_sta_fw_id_mask()`.
- Updates mac80211 `keyconf->hw_key_idx` to communicate whether a key is considered installed.
- Integrates with AP station/link teardown through `iwl_mvm_sec_key_remove_ap()`.

## Risks

- Station-mask selection is mode-sensitive. AP group keys go to multicast or broadcast internal stations, station-mode group keys fall back to AP station/link id, and pairwise keys depend on station link mapping. Wrong masks can install keys on the wrong firmware station.
- IGTK replacement removes the old key before adding the new key; add failure can leave no tracked IGTK.
- WEP uses two firmware entries with toggled multicast state. Partial failure handling removes the first upload but still needs verification across firmware versions.
- `keyconf->link_id` handling defaults non-MLO cases to link 0, so link array validity is critical.
- The source text has visible brace anomalies in this snapshot around `iwl_mvm_mld_send_key()` and `_iwl_mvm_sec_key_del()`. A build should confirm whether this file is syntactically intact in the actual compilation input.

## Test and Build Signals

- Build should cover firmware with `SEC_KEY_CMD` present and absent, because the caller switches between this file and legacy station-key logic.
- Functional tests should cover CCMP, GCMP, GCMP-256, TKIP, WEP40/WEP104, AES-CMAC, BIP-GMAC-128/256, pairwise keys, GTK, IGTK/BIGTK, SPP A-MSDU, and MFP stations.
- MLD-specific tests should add/delete keys with explicit `link_id`, remove an AP station before group keys are deleted, and verify AP-mode GTK/IGTK placement on multicast/broadcast internal stations.
- Error signals include `WARN_ON(!sta_mask)`, key-length warnings, failed firmware command returns, old IGTK removal failures, and invalid link warnings.
