# Research: sources/linux/drivers/net/wireless/ath/ath10k/core.h

## Purpose

`core.h` is the primary shared state and interface contract for the ath10k driver. It defines constants, helper macros, packet control blocks, firmware/statistics structures, station/vif/private state, crash/debug storage, device state enums, firmware feature flags, and the main `struct ath10k` object used by bus, MAC, WMI, HTT, debug, coredump, testmode, thermal, spectral, WOW, and LED code.

## Important APIs and Data Structures

- Bitfield helpers `MS`, `SM`, and `WO` support target register field extraction/composition and host-interest addressing.
- Global driver constants define scan IDs/timeouts, channel limits, noise floor, management queue limits, keepalive values, SMBIOS BDF extension layout, airtime weighting, recovery limits, and interface iteration flags.
- `ath10k_bus_str()` maps `enum ath10k_bus` values to stable strings used in firmware filenames, board names, and logs.
- `struct ath10k_skb_cb` and `struct ath10k_skb_rxcb` overlay skb control areas for TX/RX DMA addresses, flags, endpoint IDs, peer metadata, and queue/vif references. Accessors validate their size against kernel skb private storage.
- `struct ath10k_wmi` stores WMI endpoint, completions, wait queues, service bitmap, operation maps, management TX IDR, memory chunks, and RX decapsulation mode.
- Firmware/statistics structures include pdev/vdev/peer firmware stats, extended peer stats, TPC tables, DFS stats, crash data, per-peer TX stats, and firmware component/file descriptors.
- `struct ath10k_debug` holds debugfs state, firmware stats lists, HTT stats scheduling state, DFS counters, TPC buffers, firmware dbglog settings, register/memory access controls, calibration cache, and extended TX stats toggles.
- `enum ath10k_state`, `enum ath10k_firmware_mode`, `enum ath10k_fw_features`, `enum ath10k_dev_flags`, `enum ath10k_cal_mode`, `enum ath10k_crypt_mode`, and scan/tx pause enums encode major state-machine and capability dimensions.
- `struct ath10k` is the driver root object and must remain the shared ownership boundary for hardware identity, firmware images, calibration IDs, scan/mac/vdev/peer state, workqueues, locks, coredump/debug/testmode state, statistics, thermal/WOW/LED resources, NAPI, radar confirmation, bus params, coexistence, and private bus data.

## Control Flow

This header does not implement the major runtime flow, but it structures it. Bus drivers allocate an `ath10k` with space for `drv_priv`; core code populates hardware identity, firmware components, workqueues, locks, and state; MAC/WMI/HTT code then mutates the nested fields under documented locks.

Several inline helpers participate directly in flow decisions. `ATH10K_SKB_CB()` and `ATH10K_SKB_RXCB()` are used whenever TX/RX paths store driver metadata in skb control buffers. `host_interest_item_address()` converts target host-interest offsets into target addresses. `ath10k_cal_mode_str()` and `ath10k_scan_state_str()` convert internal enums into logging/debug text. `ath10k_peer_stats_enabled()` checks both the device flag and firmware service map before enabling peer statistics behavior.

Conditional compilation shapes the layout. Debug fields inside `struct ath10k` and debug helper declarations are available under `CONFIG_ATH10K_DEBUGFS`; coredump state is available under `CONFIG_DEV_COREDUMP`; station debug helpers are available under `CONFIG_MAC80211_DEBUGFS`.

## Dependencies

The header imports kernel primitives for completions, Ethernet addresses, PCI types, UUIDs, time, and LEDs. It also depends on ath10k subsystem headers for HTT, HTC, hardware definitions, target addresses, WMI, spectral scan, thermal, WOW, and code swap support, plus shared ath/regulatory/DFS infrastructure from the parent `ath` tree.

## Integration Points

- `core.c` consumes most declarations in this header to allocate, initialize, start, stop, register, unregister, and recover devices.
- MAC code uses `struct ath10k_vif`, `struct ath10k_sta`, scan state, vif maps, peer maps, `arvifs`, and mac80211 completions.
- WMI and HTT code use nested `ar->wmi`, `ar->htt`, firmware operation versions, memory chunks, completions, queues, and feature flags.
- Debug code uses `struct ath10k_debug`, firmware/TPC/DFS stats structs, and public log/debug declarations.
- Coredump code uses crash data structures and `dump_mutex` to serialize crash capture data.
- Bus-specific code relies on `drv_priv`, `hif.ops`, register tables, `bus_param`, and hardware identity fields.

## Risks

- `struct ath10k` is a dense cross-module state container. Changes to fields, locking expectations, or conditional layout can break unrelated modules.
- skb control overlays must stay within kernel-provided storage; the `BUILD_BUG_ON` checks catch size growth at build time, but semantic collisions remain a risk if another layer reuses the same area incorrectly.
- Many fields are protected by comments rather than type-level enforcement. Misusing `conf_mutex`, `data_lock`, queue locks, or `dump_mutex` can introduce races or deadlocks.
- Firmware feature flags and op-version enums drive compatibility paths. Adding a feature without updating string tables, capability derivation, and service checks can create silent misconfiguration.
- Conditional debug/coredump fields mean code must use declared wrappers and `#ifdef` boundaries instead of assuming members always exist.
- `drv_priv` must remain last and aligned because bus drivers allocate private storage after the base object.

## Test and Build Signals

- Compile-time signals include `BUILD_BUG_ON` checks for skb control block sizes and firmware feature string table size.
- Build matrices should cover debugfs enabled/disabled, mac80211 debugfs enabled/disabled, devcoredump enabled/disabled, and multiple bus configurations to catch conditional member and declaration issues.
- Runtime signals include stable state transitions through `ATH10K_STATE_OFF/ON/RESTARTING/RESTARTED/WEDGED/UTF`, correct scan state logging, and peer stats activation only when both `ATH10K_FLAG_PEER_STATS` and `WMI_SERVICE_PEER_STATS` are set.
- Regression checks should focus on lock-protected fields, skb metadata preservation through TX/RX paths, firmware feature compatibility, and crash/debug structures under optional configs.
