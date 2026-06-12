# Research: sources/linux/drivers/net/wireless/ti/wlcore/main.c

## Purpose

`main.c` is the central wlcore mac80211 driver implementation for TI wl12xx/wl18xx wireless devices. It owns firmware boot and recovery, runtime power management, interrupt processing, TX/RX scheduling glue, interface lifecycle, association/AP state, key programming, scan entry points, remain-on-channel handling, station state, channel context handling, hardware registration, sysfs/debugfs setup, and platform probe/remove integration.

## Important APIs and Data Structures

- `wl1271_ops` is the `struct ieee80211_ops` vtable registered with mac80211. It binds callbacks for start/stop, add/remove/change interface, config, TX, keying, scans, BSS changes, station state, AMPDU, channel contexts, ROC, suspend/resume, statistics, and testmode.
- Exported APIs include `wlcore_alloc_hw()`, `wlcore_free_hw()`, `wlcore_probe()`, `wlcore_remove()`, `wlcore_set_key()`, `wlcore_regdomain_config()`, `wlcore_rate_to_idx()`, `wl12xx_queue_recovery_work()`, `wl12xx_copy_fwlog()`, `wl12xx_rearm_tx_watchdog_locked()`, `wl1271_tx_dummy_packet()`, `wl1271_rx_filter_*()`, `wl1271_plt_start()`, `wl1271_plt_stop()`, `wl1271_free_sta()`, and `wlcore_update_inconn_sta()`.
- Core driver state is carried by `struct wl1271`; per-interface state by `struct wl12xx_vif`; per-station private data by `struct wl1271_station`; per-link state by `struct wl1271_link`.
- Important bitmaps and counters include `roles_map`, `links_map`, `roc_map`, `ap_ps_map`, `ap_fw_ps_map`, `rx_filter_enabled`, `tx_allocated_blocks`, `tx_blocks_available`, `active_sta_count`, `active_link_count`, and per-link packet/security sequence counters.
- Static rate/channel tables (`wl1271_rates`, `wl1271_channels`, `wl1271_rates_5ghz`, `wl1271_channels_5ghz`) seed per-device `wiphy` band data in `wl1271_init_ieee80211()`.

## Control Flow

- Platform lower drivers allocate a chip-specific `struct wl1271`, then call `wlcore_probe()`. Probe stores platform data, starts asynchronous NVS firmware loading, installs runtime PM ops, and enables autosuspend.
- `wlcore_nvs_cb()` completes device setup after NVS load: chip setup, config overrides, IRQ resource discovery, initial power-on/hardware identification, threaded IRQ registration, wake IRQ setup, chip identification, mac80211 initialization, hardware registration, and sysfs creation.
- `wl1271_op_add_interface()` initializes per-vif state, allocates mac80211 queue bases and rate/template resources, boots firmware on the first interface, optionally triggers intentional recovery when switching between single-role and multi-role firmware, enables firmware roles, initializes role-specific state, and links the vif into `wl->wlvif_list`.
- TX enters through `wl1271_op_tx()`, maps an skb to a firmware HLID and queue, enqueues to the per-link queue under `wl_lock`, manages queue watermarks, and schedules `wl1271_tx_work()` unless firmware TX is busy.
- IRQ handling starts in `wlcore_irq()`, handles ELP wake completions and suspend deferral, then calls `wlcore_irq_locked()`. The locked handler reads firmware status, processes data interrupts via `wlcore_rx()`, advances TX completions, handles firmware events, runs TX work opportunistically, and starts recovery on watchdog/error conditions.
- RX frames are deferred through `deferred_rx_queue` and `netstack_work`, while TX status is deferred through `deferred_tx_queue`; `wl1271_flush_deferred_work()` drains both to mac80211.
- Firmware recovery is queued by `wl12xx_queue_recovery_work()`. `wl1271_recovery_work()` disables interrupts, optionally reads panic logs, saves sequence state, removes all interfaces, powers down, asks mac80211 to restart hardware, and wakes queues after restart.
- Suspend/resume paths configure WoWLAN RX filters, AP/STA wake conditions, BA filtering, interrupt notification, and runtime PM force suspend/resume; runtime PM uses ELP sleep/wake through `HW_ACCESS_ELP_CTRL_REG`.
- BSS changes split into AP and STA/IBSS paths. AP changes update rates, templates, beacon/probe response, AP start/stop, ERP/HT state, and keys. STA changes update BSSID, join/association, power-save mode, HT, ARP filtering, CQM, and beacon filtering.
- Remove/stop paths cancel scans/ROC, disable firmware roles, reset TX/link state, cancel per-vif work, power off, free boot-time buffers, and reset in-memory maps.

## Dependencies

- mac80211/cfg80211 APIs: `ieee80211_alloc_hw`, `ieee80211_register_hw`, `ieee80211_queue_work`, scan/ROC/channel APIs, station state callbacks, key config, BSS config, wake-on-wireless, and wiphy capability registration.
- wlcore local subsystems: `io.h`, `tx.h`, `ps.h`, `init.h`, `debugfs.h`, `testmode.h`, `vendor_cmd.h`, `scan.h`, `hw_ops.h`, `sysfs.h`, plus ACX/command/event helpers referenced through included headers.
- Bus/platform contract: `struct wlcore_platdev_data`, `struct wl1271_if_operations`, firmware family data, platform IRQ resources, and chip-specific `wl->ops`.
- Linux kernel services: firmware loader, runtime PM, wake IRQs, threaded IRQs, workqueues, timers, completions, skb queues, mutexes/spinlocks, and bit operations.

## Integration Points

- SDIO and SPI glue files instantiate platform devices with `wlcore_platdev_data`; chip-specific wl12xx/wl18xx modules call `wlcore_alloc_hw()`, set `wl->ops`/partitions/config, then call `wlcore_probe()`.
- `rx.c` is called from the IRQ data path through `wlcore_rx()`, and returns active links for RX streaming decisions.
- `ps.c` is used for STA power-save entry/exit and AP station power-save transitions.
- `scan.c` is used by mac80211 scan callbacks and chip-specific scan implementations exported via `wl->ops`.
- `sysfs.c` is initialized/freed during hardware registration/free, and consumes `wl->fwlog` filled by `wl12xx_copy_fwlog()`.
- `testmode.c` is exposed through `CFG80211_TESTMODE_CMD(wl1271_tm_cmd)` in `wl1271_ops`.

## Risks

- Locking is delicate: IRQ, recovery, runtime PM, per-vif work cancellation, and mac80211 callbacks mix `wl->mutex`, `wl_lock`, workqueue cancellation, and direct work invocation. Several comments document deadlock-sensitive unlock/relock points.
- Firmware role switching is implemented through intentional recovery; errors during add/remove interface can leave partially configured state if cleanup paths miss a resource.
- Hardware counters wrap and are reconciled manually for TX packets, blocks, and security sequence numbers; mistakes can break flow control or encryption PN continuity after recovery/suspend.
- Scan, ROC, channel switch, and AP pending-auth flows share off-channel state (`roc_map`, `roc_vif`, pending auth timers), making race handling important.
- Runtime PM ELP wake depends on IRQ completion and timeouts; missed IRQs trigger recovery.
- Some callbacks intentionally return success while swallowing hardware errors or ignoring unsupported key-removal cases to satisfy mac80211 expectations.

## Test and Build Signals

- Build signals include successful compilation with `CONFIG_WLCORE`, `CONFIG_PM`, `CONFIG_MAC80211_MESH`, and cfg80211 testmode combinations; missing prototypes or changed mac80211 callback signatures would fail here.
- Runtime smoke signals: successful firmware/NVS load, IRQ registration, `ieee80211_register_hw()`, sysfs file creation, and visible `wl1271_notice("loaded")`.
- Functional signals: interface add/remove, STA association, AP start/stop, hardware scan completion/cancel, sched scan start/stop, TX/RX traffic, suspend/resume with WoWLAN, recovery after forced watchdog, and testmode PLT transitions.
- Regression-prone areas need tests with both SDIO and SPI lower drivers, single-role to multi-role firmware switching, encrypted AP/STA traffic, DFS/channel switch, P2P device ROC, and runtime PM autosuspend.
