# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt76x2/usb_main.c

## Purpose
This file defines the mac80211 operation table for MT76x2U and implements start, stop, channel switch, and configuration handling specific to the USB device.

## Important APIs/data structures
- `mt76x2u_start()` starts the common MT76x02U MAC, schedules periodic MAC work, and marks the PHY running.
- `mt76x2u_stop()` clears running state, stops USB TX, and stops hardware/calibration work.
- `mt76x2u_set_channel()` disables pre-TBTT, stops MAC, calls USB PHY channel setup, resets channel counters, resumes MAC, and re-enables pre-TBTT.
- `mt76x2u_config()` handles monitor and power changes from mac80211.
- `mt76x2u_ops` is the `struct ieee80211_ops` supplied to `mt76_alloc_device()`.

## Control flow
Start is a short path: start MAC, queue MAC maintenance work, then set `MT76_STATE_RUNNING`. Stop clears that state before stopping TX and hardware work. Channel switching serializes the MAC around PHY programming and always resumes/re-enables pre-TBTT after the PHY call. Config locks the mt76 mutex, updates RX filter on monitor-mode changes, recalculates configured transmit power on power changes using SAR limits and per-chain adjustment, optionally reapplies hardware TX power when running, then updates channel survey state outside the mutex when requested.

## Dependencies
It includes `mt76x2u.h` and `../mt76x02_usb.h`. It depends on mac80211 callbacks and mt76 common helpers for TX, interfaces, stations, keys, AMPDU, surveys, SAR, filters, buffered frames, and antenna reporting.

## Integration points
`usb.c` passes `mt76x2u_ops` into device allocation. `mt76_update_channel()` reaches `mt76x2u_set_channel()` through driver ops. Power and monitor changes come from mac80211 via `.config`, while most operations delegate to common MT76x02/mt76 routines.

## Risks
The monitor flag logic writes `MT_RX_FILTR_CFG` directly and must match expected hardware semantics. Power changes convert mac80211 dBm to half-dBm, apply SAR, then subtract 6 for 2x2 per-chain power; incorrect unit assumptions would skew transmit power. Channel switch resumes MAC even if PHY setup returned an error, so callers must handle the returned failure while hardware may be back online.

## Test/build signals
Build signals are successful definition of `mt76x2u_ops` and callback symbol resolution. Runtime validation includes interface start/stop, monitor mode filter behavior, channel switching under scan/association, transmit power updates visible through mac80211, and no workqueue leaks after stop.
