# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/mld/notif.c

## Purpose
This file is the central firmware notification dispatcher for the MLD op-mode. It routes RX packets either directly into the data path or through a version-validated notification handler table, supports synchronous and asynchronous handler contexts, and cancels queued async notifications when their owning driver objects are deleted.

## Important APIs/Data Structures
- `iwl_mld_rx()` and `iwl_mld_rx_rss()` are transport RX entry points for non-RSS and RSS queues.
- `iwl_mld_rx_handlers[]` maps firmware command ids to handler functions, context, accepted payload versions/sizes, object type, and cancellation callbacks.
- `struct iwl_async_handler_entry` stores a stolen RX buffer page plus its handler for deferred processing.
- `iwl_mld_delete_handlers()`, `iwl_mld_cancel_async_notifications()`, and `iwl_mld_cancel_notifications_of_object()` prune queued async work.
- Helper macros define notification version tables, handler entries, and simple object-id cancellation callbacks.

## Control Flow
Fast-path RX commands are dispatched before the generic table: MPDUs, frame release, BAR release, RX queue sync, and PHY air-sniffer notifications. Other notifications are matched against `iwl_mld_rx_handlers[]`, validated by firmware-advertised notification version and payload size, and either handled inline for `RX_HANDLER_SYNC` or queued for wiphy work for `RX_HANDLER_ASYNC`. Async handling splices the global queue into a local list, invokes each handler, frees the stolen RX buffer, and releases the entry.

## Dependencies
The dispatcher depends on many MLD modules: scan, MLO, session protection, link, TX, RX, TLC, aggregation, mac80211 integration, thermal, ROC, stats, coexistence, time sync, and FTM. It also uses firmware API headers for command ids and payload structures, transport command-string/debug helpers, notification wait queues, and debug time points.

## Integration Points
This table is the integration hub between firmware events and subsystem handlers. Object-scoped cancellation is used by link/VIF/STA/ROC/scan/FTM/NAN teardown paths to avoid handling stale async notifications after object lifetime has ended.

## Risks
Async ordering can differ from firmware arrival order when later sync notifications are handled before earlier async notifications. Handler table version/size entries must stay synchronized with firmware ABI or valid notifications may be dropped or undersized payloads may be trusted. Stolen RX buffer ownership is delicate: every queued entry must eventually free its RX buffer exactly once.

## Test/Build Signals
`iwl_mld_rx_handlers[]` and `iwl_mld_rx_handlers_num` are exported for KUnit builds. Runtime checks report invalid sizes, missing version entries, stale object ids, and duplicate cancellation assumptions.
