# Research: sources/linux/net/mac80211/ocb.c

## Purpose

`ocb.c` implements Outside the Context of a BSS mode support in mac80211. It handles joining/leaving OCB operation, opportunistic station creation from received frames, and periodic housekeeping to expire inactive peers.

## Important APIs/Data Structures

- `ieee80211_ocb_join()` configures the channel, marks OCB joined, queues housekeeping, and enables netdev carrier.
- `ieee80211_ocb_leave()` flushes stations, incomplete stations, carrier, channel, queues, and timers.
- `ieee80211_ocb_rx_no_sta()` creates an incomplete `sta_info` entry when a frame arrives from an unknown OCB peer.
- `ieee80211_ocb_work()` drains incomplete stations and runs deferred housekeeping.
- `struct ieee80211_if_ocb` owns `joined`, `incomplete_stations`, `incomplete_lock`, `housekeeping_timer`, and `wrkq_flags`.
- `OCB_WORK_HOUSEKEEPING` marks the deferred periodic cleanup task.

## Control Flow

On RX from an unknown peer, the file checks that OCB is joined and station capacity is below `IEEE80211_OCB_MAX_STA_ENTRIES`. It reads the current channel context to select the band, allocates a station, populates mandatory supported rates, queues it on `incomplete_stations`, and schedules interface work.

The work handler requires the wiphy lock and joined state, drains incomplete stations under `incomplete_lock`, moves each station through AUTH, ASSOC, and AUTHORIZED states, initializes rate control, and inserts it via RCU. It then runs housekeeping when the flag is set, expiring inactive stations and rearming the timer.

Join uses `ieee80211_link_use_channel()`, updates BSS info with OCB/BSSID changes, starts housekeeping, and enables carrier. Leave reverses this by marking not joined, flushing normal and incomplete stations, disabling carrier/offchannel state, notifying BSS changes, releasing channel context, purging queued SKBs, and deleting the housekeeping timer.

## Dependencies

This file depends on channel-context helpers, `sta_info` allocation/state/insert/flush APIs, rate control initialization, wiphy work, timers, RCU, and netdevice carrier handling. It includes `driver-ops.h` indirectly for BSS notifications and `rate.h` for `rate_control_rate_init()`.

## Integration Points

OCB join/leave are called from the cfg80211/mac80211 interface management path. RX unknown-station handling integrates with receive processing by creating peer station state lazily. Rate control is initialized once the peer is promoted to a real STA. Housekeeping integrates with the shared interface workqueue instead of doing station expiry directly in the timer callback.

## Risks

Incomplete station handling spans atomic RX allocation, spin-locked lists, wiphy work, and RCU insertion, so races with leave or duplicate insertion are the main risk. `ieee80211_ocb_finish_sta()` returns an RCU-held station, and callers must release RCU as done in `ieee80211_ocb_work()`. The hard station cap avoids unbounded peer growth but can reject new peers without eviction.

## Test/Build Signals

Build signals include changes to `sta_info`, channel-context, and timer/work APIs. Runtime signals include WARNs for missing channel context and logs when the station cap is reached. Useful tests include join/leave sequencing, unknown-peer RX station creation, duplicate peer insertion race, inactivity expiry, and leave while incomplete stations are queued.
