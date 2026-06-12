# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/ap.h

## Purpose
This header exposes AP/IBSS helper APIs for beacon templates, AP lifecycle, early AP key handling, beacon rate selection, and TIM/beacon command helpers.

## Important APIs/data structures
It declares `iwl_mld_update_beacon_template()`, `iwl_mld_start_ap_ibss()`, `iwl_mld_stop_ap_ibss()`, `iwl_mld_store_ap_early_key()`, `iwl_mld_free_ap_early_key()`, `iwl_mld_get_rate_flags()`, `iwl_mld_set_tim_idx()`, and `iwl_mld_send_beacon_template_cmd()`. It includes MLD interface types and firmware TX command definitions.

## Control flow
The header has no runtime flow. It separates AP implementation in `ap.c` from callers in mac80211 integration, key management, and debugfs code.

## Dependencies
It depends on `mld.h`, `iface.h`, and `fw/api/tx.h`, plus mac80211 types visible through those includes.

## Integration points
The prototypes are used by AP start/stop call sites and debugfs beacon injection paths. Key code can use the early-key APIs to queue or remove keys before AP firmware resources exist.

## Risks
Because helpers accept mac80211 `vif` and `bss_conf` pointers, callers must hold the expected wiphy/mac80211 locks documented by implementations. Any signature change affects multiple MLD subsystems.

## Test/build signals
Build validation comes from all users compiling against these declarations. Runtime signals are covered by AP lifecycle, beacon template, and debugfs beacon injection behavior.
