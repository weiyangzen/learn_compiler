# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/notif.h

## Purpose
This header declares the MLD firmware notification and RX dispatch interface, including async notification cleanup and object-scoped cancellation APIs.

## Important APIs/Data Structures
- `iwl_mld_rx()` and `iwl_mld_rx_rss()` are op-mode RX callbacks.
- `iwl_mld_async_handlers_wk()` is the deferred wiphy work processor.
- `iwl_mld_cancel_async_notifications()` purges all queued async notifications.
- `enum iwl_mld_object_type` defines object lifetimes for queued notification cancellation: link, STA, VIF, ROC, scan, FTM request, and NAN.
- `iwl_mld_cancel_notifications_of_object()` and `iwl_mld_delete_handlers()` remove selected queued handlers.

## Control Flow
Transport RX code enters through `iwl_mld_rx*()`. Deferred handlers run through `iwl_mld_async_handlers_wk()`, while teardown paths call the cancellation APIs before deleting driver objects.

## Dependencies
The declarations rely on MLD, NAPI, RX command buffer, wiphy work, and firmware RX packet types supplied by surrounding kernel and iwlwifi headers.

## Integration Points
This header is consumed by initialization/teardown code, NAN and ROC cleanup paths, and any module that needs to cancel stale async notifications for an object it owns.

## Risks
Object-type cancellation only works for handlers that registered both a non-NONE object type and a matching cancellation callback. Adding new async handlers without cancellation support can create use-after-free risks during teardown.

## Test/Build Signals
Compilation ensures RX callback signatures match the op-mode/transport expectations. KUnit-visible handler-table symbols in the implementation provide test coverage for table structure outside this header.
