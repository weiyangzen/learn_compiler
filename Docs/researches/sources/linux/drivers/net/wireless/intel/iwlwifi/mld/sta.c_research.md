# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/sta.c

## Purpose
`sta.c` manages mac80211 station objects in the MLD driver: allocating firmware station IDs, adding/removing per-link station entries, configuring station firmware capabilities, handling internal stations, maintaining duplicate/MPDU accounting state, and updating resources when MLO active links change.

## Important APIs/Data Structures
Public APIs include `iwl_mld_add_sta()`, `iwl_mld_remove_sta()`, `iwl_mld_fw_sta_id_from_link_sta()`, `iwl_mld_fw_sta_id_mask()`, `iwl_mld_update_all_link_stations()`, TXQ flush/wait helpers, MPDU counters, internal station add/remove helpers, and `iwl_mld_update_link_stas()`. Important structures are declared in `sta.h`: `iwl_mld_sta`, `iwl_mld_link_sta`, `iwl_mld_rxq_dup_data`, MPDU counters, PTK PN storage, and `iwl_mld_int_sta`.

## Control Flow
Station add initializes driver-private station state, TXQs, duplicate data, MPDU counters, and one firmware station per active link. Each link add allocates or reuses a firmware ID, maps it through RCU, sends `STA_CONFIG_CMD`, and marks it in firmware. Removal flushes and drains TXQs, removes queues and AP keys, sends `STA_REMOVE_CMD`, cancels object notifications, clears mappings, and frees state. `iwl_mld_update_link_stas()` first updates resources for removed links, removes old link stations, adds new link stations, configures TLC for additions, updates TXQs/keys/BAIDs, then activates links.

## Dependencies
This file depends on mac80211 station/link state, `hcmd.h`, `iface.h`, `mlo.h`, `key.h`, `agg.h`, `tlc.h`, firmware station/MAC/RX APIs, TXQ helpers, RCU, wiphy locking, and KUnit static stubs for selected exported helpers.

## Integration Points
It is central to TX/RX, key management, aggregation, TLC rate control, MLO link activation, EMLSR throughput accounting, firmware notification object cancellation, and AP/monitor/P2P internal station setup. `stats.c` and `tlc.c` both read/write per-link station fields.

## Risks
The highest risks are firmware ID leaks or stale RCU mappings on add failures, restart paths reusing IDs incorrectly, resource update ordering when active links change, command-version compatibility for `STA_CONFIG_CMD`, and lock-context assumptions around wiphy-protected dereferences. There is also a visible duplicate call fragment in the HE PPE path that should be checked in full build context.

## Test/Build Signals
KUnit tests in this group stub `iwl_mld_fw_sta_id_mask()` and exercise station-private duplicate and reorder state via `rx.c` and `agg.c`. Build coverage must validate firmware command versions, object allocation macros, RCU annotations, and exported KUnit symbol paths.
