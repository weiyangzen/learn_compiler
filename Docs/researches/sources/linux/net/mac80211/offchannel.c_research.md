# Research: sources/linux/net/mac80211/offchannel.c

## Purpose

`offchannel.c` implements mac80211 remain-on-channel and off-channel management TX support. It coordinates software-emulated channel switching, hardware remain-on-channel driver callbacks, interface power-save transitions, queued ROC work coalescing, cancellation, and cleanup.

## Important APIs/Data Structures

- `ieee80211_remain_on_channel()` creates a normal ROC request.
- `ieee80211_mgmt_tx()` transmits management frames either on-channel or through ROC.
- `ieee80211_cancel_remain_on_channel()` and `ieee80211_mgmt_tx_cancel_wait()` cancel pending or active ROC work.
- `ieee80211_ready_on_channel()` and `ieee80211_remain_on_channel_expired()` are exported driver callbacks for hardware ROC start/end.
- `ieee80211_roc_setup()` initializes ROC work items and list state.
- `ieee80211_roc_purge()` tears down ROC state globally or per interface.
- `struct ieee80211_roc_work` entries in `local->roc_list` track channel, duration, cookies, frame, started/abort/hw/on-channel flags, and sdata.

## Control Flow

ROC work is queued through `ieee80211_start_roc_work()`. If no scan, radar wait, or existing ROC blocks it, the request starts immediately through either driver `remain_on_channel` or software delayed work. Otherwise, compatible requests for the same interface and channel may be coalesced with not-started, software-started, or hardware-started work if duration constraints allow.

Hardware-assisted ROC starts by calling `drv_remain_on_channel()` and waits for `ieee80211_ready_on_channel()`, which schedules work to mark started entries and notify cfg80211 or transmit the management frame. Hardware expiry schedules `hw_roc_done`, which destroys finished entries and starts the next one.

Software ROC delays through `roc_work`, optionally stops active VIFs, sets `local->tmp_channel`, reconfigures hardware, schedules expiry, notifies userspace or transmits frames, then restores the operating channel, returns VIFs from off-channel state, recalculates idle, and starts the next ROC.

Management TX first decides whether off-channel operation is required based on interface type, association state, channel/link matching, and action frame class. It builds an SKB, updates CSA counters for AP/mesh/IBSS frames when requested, attaches ACK status unless `dont_wait_for_ack`, and either transmits directly or queues an ROC management TX request.

## Dependencies

The file depends on cfg80211 notifications/cookies, driver remain-on-channel ops, mac80211 queue stop/wake/flush helpers, scan/radar state, channel configuration, wiphy work and delayed work, managed power-save helpers, station lookup for action-frame validation, and SKB TX helpers.

## Integration Points

ROC state integrates userspace cfg80211 operations with driver callbacks and mac80211 TX. Off-channel VIF stop/return interacts with STA power-save nullfuncs, AP beacon enable state, queue stop reasons, and temporary channel configuration. Management TX uses the same ROC machinery for off-channel action frames and reports completion or expiry through cfg80211.

## Risks

The main risks are list ordering and lifetime: `ieee80211_roc_notify_destroy()` deletes and frees entries while work iterates, so loops use safe traversal where needed. Hardware ROC cancellation has a documented race with pending done work and explicitly cancels `hw_roc_done`. Coalescing is duration-sensitive; incorrect remaining-time calculations can expire requests too early or too late. Software off-channel operation must restore queues, beacons, power-save monitoring, and `tmp_channel` exactly once.

## Test/Build Signals

Build signals include driver op signature changes, cfg80211 management TX parameter changes, and wiphy work API drift. Runtime signals include WARNs for missing emulated chanctx, started-state inconsistencies, invalid cookies, and driver cancel failures. Useful tests cover normal ROC, mgmt TX off-channel, cancellation before start and after start, hardware callback ordering, software ROC on current channel versus temporary channel, scan/radar deferral, and purge during interface teardown.
