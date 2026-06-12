# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/nan.h

## Purpose
This header exposes the NAN lifecycle and notification interface for the MLD driver.

## Important APIs/Data Structures
- Lifecycle APIs: `iwl_mld_nan_supported()`, `iwl_mld_start_nan()`, `iwl_mld_nan_change_config()`, and `iwl_mld_stop_nan()`.
- Notification APIs: `iwl_mld_handle_nan_cluster_notif()` and `iwl_mld_handle_nan_dw_end_notif()`.
- Cancellation APIs: `iwl_mld_cancel_nan_cluster_notif()` and `iwl_mld_cancel_nan_dw_end_notif()`.

## Control Flow
mac80211-facing code calls the lifecycle functions to start, modify, or stop NAN. Notification dispatch calls the handlers asynchronously and uses the cancellation functions when NAN objects are removed.

## Dependencies
The header includes cfg80211 and Ethernet address helpers and relies on forward-visible MLD, mac80211, and firmware RX packet types from surrounding includes.

## Integration Points
`notif.c` uses these declarations when registering NAN notification handlers. NAN implementation uses MLO blockers, aux-sta management, and cfg80211 notification APIs behind this interface.

## Risks
The header does not forward-declare every type it names, so include order from surrounding MLD headers matters. Cancellation functions are coarse because NAN has no unique object id in the payload.

## Test/Build Signals
Successful compilation confirms that cfg80211 NAN types and MLD context declarations are available to all users of this header.
