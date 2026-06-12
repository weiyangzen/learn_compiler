# Research: sources/linux/drivers/net/wireless/realtek/rtw88/main.c

## Purpose

This file is the shared rtw88 core implementation for Realtek 802.11ac devices. It owns mac80211 hardware registration, firmware loading and recovery, power-on/off sequencing, channel and station state, watchdog-driven maintenance, scan transitions, rate adaptation setup, efuse/board information setup, and common AP/station helpers used by PCI/USB/SDIO front ends.

## Important APIs/Data Structures

- Module globals expose driver-wide knobs: `rtw_disable_lps_deep_mode`, `rtw_bf_support`, `rtw_debug_mask`, and `rtw_edcca_enabled`.
- Static channel/rate/band tables (`rtw_channeltable_2g`, `rtw_channeltable_5g`, `rtw_ratetable`, `rtw_band_2ghz`, `rtw_band_5ghz`) seed mac80211 capability registration.
- Lifecycle APIs include `rtw_core_init`, `rtw_core_deinit`, `rtw_register_hw`, `rtw_unregister_hw`, `rtw_core_start`, `rtw_core_stop`, `rtw_power_on`, and `rtw_power_off`.
- Station and VIF APIs include `rtw_sta_add`, `rtw_sta_remove`, `rtw_update_sta_info`, `rtw_vif_assoc_changed`, `rtw_vif_port_config`, `rtw_core_port_switch`, `rtw_core_check_sta_active`, and `rtw_core_enable_beacon`.
- Channel and radio APIs include `rtw_get_channel_params`, `rtw_update_channel`, `rtw_set_channel`, `rtw_chip_prepare_tx`, `rtw_set_txrx_1ss`, and `rtw_set_ampdu_factor`.
- Firmware crash handling uses `struct rtw_fwcd_hdr`, `rtw_fwcd_prep`, `rtw_fwcd_next`, `rtw_fwcd_dump`, `rtw_dump_fw`, `rtw_dump_reg`, and `rtw_fw_recovery`.

## Control Flow

- Initialization starts in `rtw_core_init()`: lists, work items, queues, locks, completions, traffic statistics, default receive filter bits, and asynchronous firmware requests are prepared. `rtw_chip_info_setup()` later reads chip/efuse/board state by temporarily powering the MAC and loading the required PHY power tables.
- Registration in `rtw_register_hw()` configures mac80211 headroom, queue counts, private data sizes, hardware feature flags, interface modes, scan/WoWLAN/SAR capability, supported bands, permanent MAC address, regulatory state, LED handling, debugfs, and finally calls `ieee80211_register_hw()`.
- Runtime start flows through `rtw_core_start()`, which invokes the chip `power_on` operation, enables the security engine, derives normal and WoWLAN LPS deep modes from firmware features, restores the RCR, schedules the watchdog, and marks the device running.
- `rtw_watch_dog_work()` is the periodic maintenance hub. Under `rtwdev->mutex`, it reschedules itself, updates traffic/busy state, computes throughput EWMA, leaves LPS before touching BB/RF, notifies coexistence code, runs PHY dynamic mechanisms, adjusts HCI RX aggregation, iterates VIFs for CSI-rate and stats reset, checks software beacon loss, and may enter LPS when one PS-capable station is idle.
- Scan start/complete paths leave LPS, optionally leave IPS for hardware scan, rewrite the VIF MAC address, notify coexistence and firmware, force DIG max coverage during scan, then restore DIG, flags, MAC address, and optional idle work on completion.
- Firmware recovery queues `fw_recovery_work`, builds a coredump buffer, dumps firmware FIFO and chip-specific crash segments, clears keys/stations/VIFs, enters IPS, and asks mac80211 to restart the hardware.

## Dependencies

- Linux/mac80211 facilities: `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, workqueues, completions, timers, SKB queues, devcoredump, regulatory/wiphy capability APIs, and RCU iteration helpers.
- rtw88 internal modules: firmware/H2C/C2H (`fw.h`), power save (`ps.h`), security CAM (`sec.h`), MAC register setup (`mac.h`), coexistence (`coex.h`), PHY (`phy.h`), efuse (`efuse.h`), TX queues (`tx.h`), debugfs/logging (`debug.h`), beamforming (`bf.h`), SAR (`sar.h`), SDIO headroom constants, and LED support.
- Chip-specific behavior is supplied through `rtwdev->chip` and `struct rtw_chip_ops`; this file orchestrates those callbacks instead of encoding per-chip register programming directly.

## Integration Points

- Bus drivers call `rtw_core_init()`, `rtw_chip_info_setup()`, `rtw_register_hw()`, `rtw_unregister_hw()`, and `rtw_core_deinit()` around their own resource management.
- `rtw_power_on()` and `rtw_power_off()` bridge chip MAC/PHY setup with HCI setup/start/stop, firmware download, and coexistence initialization.
- mac80211 callbacks implemented elsewhere depend on this file for station add/remove bookkeeping, channel changes, scan notifications, rate mask updates, beacon control, and port register programming.
- Firmware-facing integration includes asynchronous firmware loading, general PHYDM information H2Cs, media status reports, RA info, scan density completion, and C2H work dispatch.
- PHY integration is direct: `rtw_set_channel()` computes channel metadata and calls chip channel programming plus `rtw_phy_set_tx_power_level()`, while the watchdog runs `rtw_phy_dynamic_mechanism()`.

## Risks

- Locking matters: many runtime flows assume `rtwdev->mutex` is held, while recovery deliberately unlocks around synchronous work cancellation in `rtw_core_stop()`.
- Firmware load is asynchronous but many paths wait on completions. Missing completion handling or firmware release can deadlock probe/remove or leak firmware blobs.
- Recovery tears down mac80211-visible state and then restarts the hardware; any mismatch between station/VIF cleanup and mac80211 restart can leave stale MAC IDs, CAM entries, or TX queues.
- Rate adaptation masks combine station capabilities, efuse NSS, current band, RSSI level, and user bitrate masks. Incorrect mask recovery can leave a station with no usable rates or unsupported rates.
- Channel calculations set SAR band, primary subchannel index, center-channel-by-bandwidth cache, coexistence notifications, and RFK scheduling. A narrow channel change can affect regulatory power, coexistence, and later TX power programming.
- Several global module/debug knobs affect all devices, not a single `rtw_dev`.

## Test/Build Signals

- Build signal: this object must resolve many exported symbols (`rtw_core_init`, `rtw_register_hw`, `rtw_power_on`, `rtw_dump_fw`, etc.) consumed by bus and chip modules.
- Probe signal: successful firmware request messages, efuse parsing, chip info setup, and `ieee80211_register_hw()` indicate the core path is coherent.
- Runtime signal: watchdog debug, traffic throughput updates, C2H processing, scan notify completion, LPS transitions, and RA updates show the periodic paths are alive.
- Failure signal: firmware load errors, invalid channel warnings, unsupported RFE errors, devcoredump creation, `firmware crash, start reset and recover`, and registration/regulatory hint errors identify the main failure branches.
