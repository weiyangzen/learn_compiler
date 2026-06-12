# Research: sources/linux/net/mac80211/pm.c

## Purpose

`pm.c` implements mac80211 suspend handling and WoWLAN wakeup reporting. It quiesces scans, ROC, aggregation, queues, timers, interfaces, and hardware according to whether WoWLAN keeps the device active during system suspend.

## Important APIs/Data Structures

- `__ieee80211_suspend()` is the central suspend routine for `struct ieee80211_hw`.
- `ieee80211_report_wowlan_wakeup()` exports wakeup reporting from drivers to cfg80211.
- `ieee80211_sched_scan_cancel()` stops scheduled scan and notifies cfg80211 when needed.
- `local->suspending`, `local->quiescing`, `local->suspended`, and `local->wowlan` drive suspend state.
- `struct cfg80211_wowlan` controls whether WoWLAN is enabled and whether the `any` trigger keeps more state active.

## Control Flow

If no interface is open, suspend skips directly to marking the device suspended. Otherwise it marks `suspending`, cancels scan, DFS CAC, ROC work, and virtual monitor interfaces, then tears down BA sessions unless WoWLAN `any` is active. Scheduled scan is kept only for WoWLAN `any`.

The function stops all queues for the suspend reason, synchronizes network processing, flushes queues, marks `quiescing`, flushes the mac80211 workqueue, and deletes timers/work that should not run while suspended. With WoWLAN enabled, it quiesces station auth/assoc work, restores PS state for associated power-save stations if needed, and calls `drv_suspend()`. Driver errors unwind queue stop and BA block state; positive return lets cfg80211 disconnect interfaces.

Without WoWLAN, mac80211 removes running driver-created interfaces except AP VLAN and monitor, quiesces station interfaces, flushes tailroom work, expects all channel contexts to be gone, and stops the device. The final suspend label marks `suspended`, clears `quiescing` and `suspending`, and returns success.

## Dependencies

The file depends on scan/DFS/ROC cleanup helpers, aggregation teardown, station iteration, queue stop/wake/flush APIs, workqueue and timer APIs, driver suspend/remove-interface/stop-device operations, managed station quiesce logic, cfg80211 scheduled scan and WoWLAN reporting, and LED/mesh headers through mac80211 internals.

## Integration Points

Suspend is part of the hardware lifecycle and feeds into resume through the broader reconfiguration path. It interacts with all active interface types, station aggregation state, scheduled scan ownership, ROC machinery from `offchannel.c`, and driver WoWLAN support. Wakeup reporting maps a driver `ieee80211_vif` back to `wireless_dev` for cfg80211 notification.

## Risks

Ordering is critical: flags are made visible with barriers before cancellation/quiesce phases, queues are stopped before flush, and timers/work are cancelled before suspended state. WoWLAN error handling must restore queues and BA-block flags or later TX can remain stuck. Positive driver suspend return is special and intentionally leaves cfg80211 to disconnect. Interface removal assumes channel contexts are released afterward and warns if not.

## Test/Build Signals

Build signals include driver op API changes, WoWLAN struct changes, and queue/timer helper changes. Runtime signals include WARNs for unexpected channel contexts or positive suspend return not equal to one. Useful tests cover suspend with no open interfaces, normal suspend without WoWLAN, WoWLAN `any`, WoWLAN driver error unwind, in-progress station auth/assoc quiesce, BA session blocking, scheduled scan retention/cancel, and wakeup reporting.
