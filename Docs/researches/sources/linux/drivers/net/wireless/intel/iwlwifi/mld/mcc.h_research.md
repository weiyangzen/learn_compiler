# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/mcc.h

## Purpose
This header declares the MCC/regulatory helper API used by firmware startup and notification handling in the MLD driver.

## Important APIs/data structures
- `iwl_mld_init_mcc()` initializes regulatory state after firmware configuration.
- `iwl_mld_handle_update_mcc()` handles firmware MCC update notifications.
- `iwl_mld_update_changed_regdomain()` refreshes the current firmware regulatory domain and applies it if changed.
- `iwl_mld_get_regdomain()` requests a regdomain for an alpha2/source pair and returns allocated cfg80211 regulatory data.

## Control flow
The header has no executable flow. It exposes functions implemented in `mcc.c`; callers are responsible for following ownership rules for `iwl_mld_get_regdomain()` results.

## Dependencies
It relies on `struct iwl_mld`, `struct iwl_rx_packet`, `struct ieee80211_regdomain`, and `enum iwl_mcc_source` being visible through included MLD and firmware headers in callers.

## Integration points
`fw.c` uses `iwl_mld_init_mcc()` in the firmware start sequence. Firmware notification dispatch uses `iwl_mld_handle_update_mcc()`. Regulatory refresh paths can use `iwl_mld_update_changed_regdomain()`.

## Risks
The allocated-regdomain ownership contract is easy to misuse; each non-error return from `iwl_mld_get_regdomain()` must be freed by the caller after applying or inspecting it.

## Test/build signals
Compilation validates prototype consistency between firmware startup, notification registration, and `mcc.c`. Runtime regulatory tests should ensure no leaks or double-frees around returned regdomains.
