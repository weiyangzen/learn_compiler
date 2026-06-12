# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/roc.h

## Purpose

This header declares the MLD remain-on-channel lifecycle and notification handler APIs.

## Important APIs/Data Structures

- `iwl_mld_start_roc()` starts a ROC operation for a vif/channel/duration/type.
- `iwl_mld_cancel_roc()` cancels the active ROC for a vif.
- `iwl_mld_handle_roc_notif()` handles firmware ROC notification packets.

## Control Flow

The header exposes callbacks used by mac80211 operations and the notification dispatcher. Actual state transitions and cleanup are implemented in `roc.c`.

## Dependencies

It includes mac80211 types and relies on MLD and RX packet declarations supplied by broader driver headers.

## Integration Points

`roc.c` implements the functions. `notif.c` registers `iwl_mld_handle_roc_notif()` as an object-scoped async handler for ROC notifications.

## Risks

The API assumes one active ROC activity is stored in vif private state. Callers must pair start and cancel/destroy paths and must not invoke these helpers for unsupported vif types.

## Test/Build Signals

Build confirms callback prototypes match mac80211 and `roc.c`. Runtime validation comes from ready/expired notifications delivered to mac80211.
