# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/roc.c

## Purpose

This file implements remain-on-channel support for the MLD driver. It maps mac80211 ROC requests to firmware ROC activities, blocks EMLSR while ROC is active, manages an auxiliary station for ROC TX, handles cancelation, and processes firmware ROC notifications.

## Important APIs/Data Structures

- `iwl_mld_start_roc()` starts ROC for P2P device or station vifs.
- `iwl_mld_cancel_roc()` sends firmware REMOVE, cancels pending ROC notifications, and destroys local ROC state.
- `iwl_mld_handle_roc_notif()` handles firmware start/end/failure notification.
- `mld_vif->roc_activity` records the active firmware activity or `ROC_NUM_ACTIVITIES` when idle.
- `struct iwl_roc_req` is the firmware command payload, including activity, aux station id, channel info, max delay, duration, and node address.

## Control Flow

Start flow validates vif type, maps P2P normal ROC to discovery, P2P management TX to negotiation, and station ROC to hotspot. It ensures only one ROC of each firmware activity exists, blocks EMLSR on active interfaces, adds the aux station, sends ADD `ROC_CMD`, and records the activity.

Cancel flow validates vif type, returns if no activity is running, sends REMOVE `ROC_CMD`, cancels queued ROC async notifications by object id, then destroys ROC state. Destruction clears `roc_activity`, unblocks EMLSR, waits with `synchronize_net()` so TX observes the cleared state, flushes aux-station queues, and removes the aux station. Notification flow reports ready-on-channel on successful start, otherwise removes/destroys state and reports ROC expiration.

## Dependencies

The file depends on cfg80211/mac80211 ROC types, MLD aux station helpers, queue flushing, EMLSR block/unblock APIs from `mlo.c`, firmware time-event/context APIs, band conversion, and object-scoped notification cancellation from `notif.c`.

## Integration Points

mac80211 ROC callbacks call start/cancel. `notif.c` dispatches `ROC_NOTIF` asynchronously and can cancel queued ROC notifications. TX paths likely consult `mld_vif->roc_activity`, which is why destruction synchronizes with networking before flushing queues.

## Risks

If `iwl_mld_start_roc()` fails after adding the aux station but before command success, the shown path returns without removing the aux station or unblocking EMLSR, so callers or later cleanup must account for that risk. Firmware supports one ROC per activity; duplicate activity detection warns and returns busy. Races with firmware expiration are handled by canceling queued async notifications after synchronous REMOVE response.

## Test/Build Signals

Build validates firmware ROC command fields and mac80211 ROC enum coverage. Runtime logs report unsupported vif types, command send failures, and unexpected firmware notifications. Tests should cover start failure unwind, duplicate activity rejection, cancellation racing with firmware notification, and EMLSR unblock on destroy.
