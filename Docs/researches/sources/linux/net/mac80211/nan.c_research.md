# Research: sources/linux/net/mac80211/nan.c

## Purpose

`nan.c` implements mac80211 support for NAN mode scheduling and NAN data interface carrier state. It translates cfg80211 local and peer NAN schedule descriptions into mac80211 channel objects, channel-context assignments, driver notifications, and NDI carrier decisions.

## Important APIs/Data Structures

- `ieee80211_nan_set_local_sched()` installs a local NAN availability schedule from `struct cfg80211_nan_local_sched`.
- `ieee80211_nan_sched_update_done()` is exported for drivers to complete deferred schedule updates.
- `ieee80211_nan_set_peer_sched()` installs per-peer schedules on `sta->sta.nan_sched`.
- `ieee80211_nan_update_ndi_carrier()` turns NAN data interface carrier on only when an authorized peer has a common slot.
- `struct ieee80211_nan_sched_cfg` stores local `channels`, `schedule`, availability blob, deferred flag, and removed-channel bookkeeping.
- `struct ieee80211_nan_channel` wraps a `chanreq`, channel-entry bytes, needed RX chains, and `chanctx_conf`.
- `struct ieee80211_nan_peer_sched` stores peer metadata, variable-length `channels`, maps, and optional ULW data.

## Control Flow

Local schedule updates start by validating channel count and availability blob length. The function backs up the current schedule, marks channels absent from the new schedule in `sdata->u.nan.removed_channels`, removes them immediately unless the update is deferred, then either updates existing channels or allocates free channel slots and assigns channel contexts. It rebuilds the slot schedule as pointers into the local channel array and notifies the driver with `BSS_CHANGED_NAN_LOCAL_SCHED`.

Deferred updates leave removed channels active until `ieee80211_nan_sched_update_done()`. That callback updates NDI carrier state, clears the deferred flag, removes channels marked in the removed-channel bitmap, recalculates SMPS for retained channel contexts, clears removed-channel state, and reports success to cfg80211.

Peer schedule updates allocate a fresh peer schedule, copy metadata and optional ULW, derive compatible peer channels from local channels, build map slot pointers, install the schedule on the STA before notifying the driver, and roll back on driver failure.

## Dependencies

The file depends on cfg80211 NAN structs and helpers, mac80211 channel-context helpers, `sta_info` lookup/list traversal, driver ops such as `drv_vif_cfg_changed()` and `drv_nan_peer_sched_changed()`, and netdevice carrier APIs. All externally visible mutations assert the wiphy lock.

## Integration Points

Local schedule changes update channel contexts and notify drivers through `BSS_CHANGED_NAN_LOCAL_SCHED`. Peer schedule changes are attached to `struct ieee80211_sta` and propagated through the NAN peer driver callback. NDI carrier state integrates NAN scheduling with the Linux netdevice layer by checking local/peer common slots before calling `netif_carrier_on()` or `netif_carrier_off()`.

## Risks

Pointer stability is delicate: schedules store pointers into channel arrays, and compaction must rewrite peer map slot pointers before moving channels. Deferred updates can temporarily leave removed channels present, so rollback and completion paths must keep `removed_channels`, `deferred`, and driver notifications consistent. Channel-context reference handling also matters because a NAN channel can be initialized without an assigned context in some paths.

## Test/Build Signals

Build coverage should catch struct/API drift in cfg80211 NAN types, channel-context helpers, and driver ops. Runtime signals include WARNs for mismatched channel updates, missing deferred state on completion, missing NMI/NDI assumptions, and driver callback failures. Useful tests would exercise immediate schedule updates, deferred update completion, rollback after channel assignment failure, peer schedule replacement failure, and NDI carrier transitions with and without common slots.
