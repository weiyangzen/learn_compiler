# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/tlc.h

## Purpose
`tlc.h` declares the MLD transmit link control interface used to configure firmware rate control and consume TLC notifications.

## Important APIs/Data Structures
The header declares per-link configuration, all-active-link configuration for a station, TLC notification handling, debug-host-command TLC sending, and PHY-update reconfiguration. It defines no private structures.

## Control Flow
Station and link lifecycle code call configuration APIs after a link station exists and when PHY/channel context changes. Firmware notification dispatch calls `iwl_mld_handle_tlc_notif()` for rate/A-MSDU updates. Debug paths can use `iwl_mld_send_tlc_dhc()`.

## Dependencies
It includes `mld.h` and relies on mac80211 VIF, BSS config, and station/link-station types from included driver/mac80211 headers.

## Integration Points
The header is used by `sta.c` when adding or updating link stations and by notification routing code for TLC updates. It also connects TLC state to `stats.c` through `iwl_mld_link_sta::last_rate_n_flags`.

## Risks
Callers must ensure link stations are already known to firmware and that wiphy/RCU lock expectations are satisfied. The API does not encode whether a given firmware command version is supported; unsupported versions are handled only in implementation.

## Test/Build Signals
Compile coverage checks prototype consistency with `tlc.c` and station callers. There are no direct KUnit tests in the listed files.
