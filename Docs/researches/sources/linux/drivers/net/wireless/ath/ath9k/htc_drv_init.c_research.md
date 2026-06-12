# Research: sources/linux/drivers/net/wireless/ath/ath9k/htc_drv_init.c

## Purpose

This file is the ath9k HTC USB driver's module and device bring-up layer. It owns module parameters, target readiness waits, HTC service binding, WMI-backed register access for `struct ath_hw`, private hardware allocation, mac80211 capability registration, firmware-version validation, and staged teardown for probe, disconnect, suspend, and resume.

## Important APIs/Data Structures

- `ath9k_htc_probe_device()` allocates `struct ieee80211_hw`, waits for firmware readiness, creates WMI, connects HTC services, initializes hardware/mac80211 state, and publishes `htc_handle->drv_priv`.
- `ath9k_init_htc_services()` connects WMI command, beacon, CAB, UAPSD, management, and four data services to firmware endpoints and then calls `htc_init()`.
- `ath9k_init_priv()` allocates `struct ath_hw`, installs WMI register ops in `ah->reg_ops`, wires `struct ath_common`, initializes locks, tasklets, work items, timers, queues, channels/rates, crypto, miscellaneous state, and Bluetooth coexistence.
- WMI register callbacks include `ath9k_regread()`, `ath9k_multi_regread()`, `ath9k_regwrite()`, buffered multi-write helpers, and RMW helpers with a fallback for old firmware without RMW support.
- `ath9k_set_hw_capab()` fills mac80211/wiphy capabilities, interface combinations, queue counts, headroom, bands, antenna masks, permanent address, and extended features.
- Module parameters include debug mask, hardware crypto disable, Bluetooth coexistence enable, power-save enable, development firmware use, and LED blinking.

## Control Flow

- Module load enters `ath9k_htc_init()`, which initializes the USB HIF layer; module exit calls `ath9k_hif_usb_exit()`.
- Probe allocates mac80211 private state, waits up to one second for the HTC target-ready completion, creates WMI, connects each HTC service, configures target credits based on device info, and completes HTC setup.
- Hardware initialization proceeds through `ath9k_init_device()`: initialize private `ath_hw`, set hw/wiphy capabilities, query firmware version, initialize regulatory state, initialize TX/RX queues, disable hardware until mac80211 starts it, register the hardware, set regulatory hints, create debugfs, print hardware name, initialize LEDs, and start rfkill polling.
- Error paths unwind in reverse order: RX cleanup, TX cleanup, hardware deinit/free, WMI stop/destroy, USB URB deallocation, and `ieee80211_free_hw()`.
- Resume waits for the target to become ready again, reconnects HTC services using stored device IDs, and reconfigures LEDs; suspend moves the hardware to full sleep.

## Dependencies

- Includes `htc.h`, which supplies HTC, WMI, ath9k common, USB HIF, mac80211, queue, LED, debug, and hardware declarations.
- Uses `htc_connect_service()`, `htc_init()`, WMI command IDs, and service IDs from the HTC/WMI layer.
- Depends on `ath9k_hw_init()`, `ath9k_hw_deinit()`, `ath9k_hw_disable()`, EEPROM accessors, regulatory helpers, mac80211 registration APIs, LED helpers, rfkill helpers, and TX/RX initialization exported by other ath9k HTC files.
- USB register and EEPROM access are mediated through WMI, so all `REG_READ`, `REG_WRITE`, and `REG_RMW` users below `ath_hw` depend on the callbacks installed here.

## Integration Points

- This is the glue between USB transport discovery and the generic ath9k hardware core: it creates an `ath_hw` instance whose register operations issue WMI commands instead of direct MMIO.
- `ath9k_htc_ops` from `htc_drv_main.c` is passed to `ieee80211_alloc_hw()`, making this file responsible for pairing mac80211 callbacks with initialized private state.
- Endpoint IDs produced by `ath9k_init_htc_services()` are stored in `struct ath9k_htc_priv` and later drive TX endpoint selection, RX callbacks, beacon handling, and WMI command delivery.
- Firmware-version checks set `HTC_FWFLAG_NO_RMW`, which changes how the hardware register RMW macro behaves for all later reset/init code.
- `ath9k_usb_bus_ops` provides EEPROM and cacheline hooks used by `ath9k_hw_init()`.

## Risks

- Register buffering counters are atomic, but the actual WMI multi-write/RMW arrays also rely on mutexes and exact flush pairing; unbalanced enable/flush paths can defer hardware writes indefinitely.
- `ath9k_multi_regread()` uses fixed local arrays of eight registers, so callers must keep counts within that implicit bound.
- Firmware readiness and command waits use one-second or 100 ms timeouts; probe/resume can fail if firmware is slow or if target-ready accounting is mismatched.
- Older firmware without RMW support falls back to read/modify/write over separate WMI operations, which is less atomic and can be sensitive to concurrent register users.
- Probe and disconnect are sensitive to initialization order because WMI event tasklets are allowed only after `priv->initialized` is published with a write memory barrier.

## Test/Build Signals

- Build signal: this file must compile with `CONFIG_MAC80211_LEDS`, `CONFIG_PM`, and base configurations because several sections are conditional.
- Probe signal: logs should show HTC initialized with expected credits, valid firmware version, RMW support state, endpoint IDs, and hardware name.
- Failure-path signal: injecting service, firmware-version, TX init, or RX init failure should unwind without leaked `ieee80211_hw`, WMI objects, URBs, or `ath_hw`.
- Runtime signal: hardware reset paths below `ath_hw` should succeed through the WMI-backed register callbacks installed here.
- Resume signal: after suspend/resume, service reconnection and LED reconfiguration should complete without requiring a fresh probe.
