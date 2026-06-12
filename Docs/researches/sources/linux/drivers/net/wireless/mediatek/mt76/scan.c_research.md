# Research: sources/linux/drivers/net/wireless/mediatek/mt76/scan.c

## Purpose
This file implements shared mt76 hardware scan orchestration for mac80211. It sequences scan channels, offchannel transitions, beacon wait behavior on passive channels, probe request injection, and scan cancellation/completion.

## Important APIs/Data Structures
Exports include `mt76_hw_scan`, `mt76_cancel_hw_scan`, and `mt76_abort_scan`; `mt76_scan_work` and `mt76_scan_rx_beacon` are internal/shared callbacks. The primary state is `dev->scan`, including request, VIF, selected PHY/link, current channel, channel index, and beacon wait flags.

## Control Flow
`mt76_hw_scan` selects the PHY, rejects concurrent scan/ROC/reset, gets a VIF phy link, initializes `dev->scan`, and queues work. `mt76_scan_work` advances channels, restores the main channel when needed, waits for beacons on no-IR/radar channels, sends active probes when allowed, and requeues itself for dwell time. Completion clears scan state, restores channel/offchannel state, releases the VIF link, and notifies mac80211 unless MCU reset is active.

## Dependencies
Dependencies include mac80211/cfg80211 scan APIs, mt76 channel helpers, VIF link helpers, TX path `mt76_tx`, spinlocks, and delayed work.

## Integration Points
It plugs into driver `hw_scan`/`cancel_hw_scan` callbacks and RX beacon handling so passive-channel dwell can be shortened after a beacon is observed.

## Risks
Scan state is shared between delayed work, RX beacon notification, abort, and reset handling. Incorrect locking or missed completion can leave `MT76_SCANNING`, offchannel state, or VIF link references stuck.

## Test/Build Signals
Runtime signals include successful active and passive scans, correct channel restoration after abort, no scan completion during MCU reset, and probe requests on active channels.
