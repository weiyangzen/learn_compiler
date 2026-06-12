# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/sta.h

## Purpose
`sta.h` defines the MLD station data model and declares station lifecycle/resource APIs. It bridges mac80211 station/link objects with firmware station IDs and driver-private per-link state.

## Important APIs/Data Structures
`struct iwl_mld_sta` is embedded in `ieee80211_sta::drv_priv` and stores the owning vif, station state/type, MLD pointer, duplicate detection array, TID-to-BAID map, TX antenna state, default link station, RCU link-station pointers, PTK PN arrays, and MPDU counters. `struct iwl_mld_link_sta` stores per-link firmware ID, firmware presence, signal average, and last TLC rate. `struct iwl_mld_rxq_dup_data` tracks last sequence/subframe per RX queue and TID. `struct iwl_mld_int_sta` models firmware-only stations such as broadcast, multicast, aux, and monitor stations.

## Control Flow
Inline helpers convert mac80211 pointers to MLD-private structures and clean up station/link private allocations on mac80211 teardown. The prototypes define the lifecycle: add station, update all link station commands, flush/wait TXQs, remove station, count MPDUs, add/remove internal stations, and update link stations after link-mask changes.

## Dependencies
The header depends on mac80211, `mld.h`, `tx.h`, firmware station type enums, RCU, spinlocks, and driver allocation/cleanup macros. Its lock-checking dereference macro assumes the wiphy mutex protects link-station topology.

## Integration Points
The structures are shared by `sta.c`, `rx.c`, `agg.c`, `tlc.c`, `stats.c`, key code, TXQ management, and KUnit helpers. Firmware ID mappings in `mld->fw_id_to_link_sta` point back to the link station objects declared here.

## Risks
Fields are split between `zeroed_on_hw_restart` and restart-persistent areas; moving fields across that boundary can break recovery semantics. Cleanup assumes inactive MLO links were removed before station cleanup. Per-queue MPDU counters are optional, so users must null-check.

## Test/Build Signals
KUnit tests allocate `iwl_mld_sta` and `iwl_mld_link_sta` in `tests/utils.c`, exercise duplicate detection in `tests/rx.c`, and use fake firmware-ID masks in `tests/agg.c`. Compile coverage validates private-size assumptions and inline cleanup helpers.
