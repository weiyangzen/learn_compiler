# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/mld.h

## Purpose
This header defines the core MLD op-mode state, documentation, cleanup conventions, common helpers, op-mode/mac80211 access macros, RX handler metadata, firmware ID allocation macro, and cross-module declarations for firmware lifecycle and utilities.

## Important APIs/data structures
- `struct iwl_mld` is the central driver object embedded behind `ieee80211_hw->priv`.
- `CLEANUP_STRUCT()` and `iwl_cleanup_mld()` reset restart-sensitive state while preserving fields that must survive firmware restart.
- `struct iwl_mld_mod_params` and `iwlmld_mod_params` expose the MLD power scheme module parameter.
- Access macros `IWL_OP_MODE_GET_MLD()` and `IWL_MAC80211_GET_MLD()` retrieve MLD state.
- `struct iwl_rx_handler` and `struct iwl_notif_struct_size` describe firmware notification dispatch metadata.
- `IWL_MLD_ALLOC_FN()` generates firmware ID allocators for VIF/link/station-like mappings.
- Helpers convert bands, map legacy rates, choose LMAC ID, get valid antenna masks, set rfkill state, and look up FW link IDs.

## Control flow
The header defines the cleanup model used during hardware restart: fields in each `zeroed_on_hw_restart` group are reset, scan state is reset, D3 is cleared, and low-latency restart cleanup is invoked. The allocation macro performs randomized or deterministic search for an unused FW ID slot, stores the mac80211 pointer with RCU assignment, and returns `-ENOSPC` when full.

## Dependencies
It includes transport, op-mode, firmware runtime, notification wait, numerous firmware API headers, debug support, notification/scan/rx/thermal/low-latency/constants/PTP/time-sync/FTM/NAN headers, Linux LED support, and mac80211. Because many subsystem headers include `mld.h`, it is the primary shared contract for this MLD subset.

## Integration points
Every listed `.c` file includes `mld.h` directly or indirectly. `mld.c` constructs and owns the core object. `fw.c` uses firmware lifecycle declarations and antenna helpers. `iface.c`/`link.c` use FW ID mapping arrays and allocation macro expansions. `mac80211.c` uses the access macros, private data sizes, flags, and helpers. `low_latency.h` state is embedded in `struct iwl_mld`.

## Risks
`struct iwl_mld` has explicit restart-persistence boundaries; putting a field in the wrong group can either lose state needed for recovery or retain stale firmware state. `IWL_MLD_ALLOC_FN()` relies on matching field names such as `fw_id_to_vif`, `fw_id_to_bss_conf`, and `fw_id_to_link_sta`; misuse would fail at build time or map IDs incorrectly. RCU pointer arrays require careful locking and cleanup. The header is broad, so include-order or circular dependency changes can have large build impact.

## Test/build signals
Build signals include successful compilation of all MLD modules using `struct iwl_mld`, generated allocation functions, and exported KUnit symbols. Runtime signals include correct restart cleanup, valid FW ID mapping/dereference, antenna mask reporting, rfkill state changes, band/rate conversions, and notification handler cancellation by object ID.
