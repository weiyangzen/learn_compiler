# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_drv_main.c

## Purpose

This file is the ath9k HTC driver's mac80211 control plane. It implements power-save reference counting, channel reset and reconfiguration, virtual-interface and station lifecycle management, firmware rate/aggregation commands, ANI scheduling, filters, key configuration, BSS state handling, TSF operations, scanning hooks, and the exported `struct ieee80211_ops ath9k_htc_ops`.

## Important APIs/Data Structures

- `ath9k_htc_ops` is the mac80211 callback table for TX, start/stop, interface add/remove, config, filters, station add/remove, queue configuration, rate-control update, BSS changes, keys, TSF, AMPDU, scan, rfkill, coverage class, bitrate masks, stats, antenna reporting, and channel-switch beacons.
- `ath9k_htc_start()` and `ath9k_htc_stop()` transition hardware between stopped and active states, issuing WMI init/receive/intr commands and draining TX/RX/tasklets on stop.
- `ath9k_htc_set_channel()` and `ath9k_htc_reset()` drain firmware and host TX/RX state, reset `ath_hw`, restart receive, set firmware PHY mode, re-enable interrupts, restart HTC, and reconfigure VIF/beacon state.
- `ath9k_htc_add_interface()`, `ath9k_htc_remove_interface()`, monitor-interface helpers, and station helpers manage firmware VAP/node resources with local slot bitmaps.
- `ath9k_htc_setup_rate()`, `ath9k_htc_send_rate_cmd()`, and aggregation helpers translate mac80211 station capabilities into target WMI commands.
- `ath9k_htc_ps_wakeup()` and `ath9k_htc_ps_restore()` manage `ps_usecount`, idle/network sleep state, and full-sleep transitions under `htc_pm_lock`.

## Control Flow

- Start locks `priv->mutex`, wakes the chip, flushes target receive, resolves the initial channel, resets hardware, sets firmware PHY mode, sends target init/start-receive commands, initializes host receive filters, updates target capabilities, clears `ATH_OP_INVALID`, starts HTC transport, wakes mac80211 queues, starts TX cleanup, and starts Bluetooth coexistence.
- Stop disables interrupts, drains target TX and RX through WMI, kills RX and TX-related tasklets, drains pending WMI events and TX queues, cancels work items, stops ANI and Bluetooth coexistence, removes monitor state, disables hardware/PHY, enters full sleep, and marks the device invalid.
- Interface add creates a firmware VAP, creates a per-VIF firmware node for management transmission, recomputes the MAC/BSSID mask, updates VIF counts, assigns beacon slots for AP/mesh/IBSS, updates hardware opmode, and starts ANI when needed.
- BSS changes update association counts, primary BSSID/AID, beacon enablement and interval state, TSF adjustment, slot time, and HT rate information.
- Config changes handle idle/power-save flags, monitor mode, channel changes, and transmit-power limits while serializing with the main mutex and power-save wake/restore.
- AMPDU actions forward TX aggregation start/stop to firmware and update per-station TID state; RX aggregation actions are accepted without target work.

## Dependencies

- Includes `htc.h` for driver-private structures, WMI macros, endpoint state, beacon helpers, TX/RX helpers, and ath9k common declarations.
- Relies on mac80211/cfg80211 types such as `struct ieee80211_hw`, `struct ieee80211_vif`, `struct ieee80211_sta`, `struct ieee80211_bss_conf`, `struct ieee80211_ampdu_params`, and BSS/config change flags.
- Calls hardware functions from `hw.c` and operation wrappers from `hw-ops.h`, including reset, setpower, opmode, TSF, filters, global timing, calibration, ANI, and TX power helpers.
- Uses firmware WMI commands for VAP/node create/remove, mode set, receive start/stop, interrupt enable/disable, TX queue drain, rate update, aggregation enable, capability update, and bitrate masks.

## Integration Points

- `ath9k_htc_ops` is installed by `htc_drv_init.c` during `ieee80211_alloc_hw()`, so every mac80211 lifecycle event enters this file after probe.
- TX callbacks call `ath9k_htc_tx_get_slot()`, `ath9k_htc_tx_start()`, and queue stop helpers in `htc_drv_txrx.c`.
- Reset and channel paths coordinate with the host transport through `htc_start()` and WMI drain/event-drain calls.
- Beacon configuration hooks call HTC beacon helpers not defined in this subset, while this file owns when beacon state must be refreshed.
- Hardware power-save wrappers are also exposed to `ath_common` through `ath_ps_ops` installed in `htc_drv_init.c`.

## Risks

- Most operations require both `priv->mutex` and power-save wake/restore; missing either can race firmware commands with reset/sleep transitions.
- VIF and station slot bitmaps must stay synchronized with target VAP/node state; failed WMI commands in the middle of add/remove paths can leak or double-free firmware slots.
- Monitor mode is special because firmware requires an explicit VAP/node, while mac80211 exposes monitor as a config flag; transitions must not conflict with normal interfaces.
- Association and ANI counters depend on matching add/remove and BSS change events; incorrect counts can leave ANI stopped while connected or running while idle.
- `ath9k_htc_sta_rc_update_work()` recovers `struct ieee80211_sta` via `drv_priv` containment, so work cancellation before station removal is critical.

## Test/Build Signals

- Build signal: the `struct ieee80211_ops` initializer must match the active kernel mac80211 callback signatures, including channel-context emulation callbacks.
- Start/stop signal: repeated interface up/down should show balanced WMI init/receive/intr commands, no stuck queues, and no tasklet/work use after stop.
- Interface signal: AP, station, IBSS, mesh, P2P, and monitor mode should create/remove target VAP/node state without exhausting slots.
- Channel signal: scan/offchannel and normal channel changes should drain TX/RX, reset hardware, restart receive, and reconfigure beacons without TX queue stalls.
- Rate/AMPDU signal: station add, supported-rate changes, HT changes, and BA session transitions should produce target rate and aggregation updates and valid TX status.
