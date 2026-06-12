# Research: sources/linux/drivers/net/wireless/broadcom/b43/main.c

## Purpose

`main.c` is the central Broadcom b43 mac80211 driver implementation. It registers the module, describes supported SSB/BCMA cores, allocates the `ieee80211_hw` device, attaches wireless cores, loads firmware, initializes the chip, starts and stops the MAC, handles interrupts, exposes mac80211 callbacks, manages transmit queues, beacon templates, hardware crypto keys, QoS parameters, rfkill, resets, and bus-specific probe/remove paths.

The file is both the driver lifecycle coordinator and a collection of shared hardware helpers. Lower-level PHY-specific logic is delegated through `struct b43_phy_operations`, while packet movement is delegated to DMA/PIO and frame formatting helpers.

## Important APIs/Data Structures

- Module parameters: `bad_frames_preempt`, `fwpostfix`, `hwpctl`, `nohwcrypt`, `hwtkip`, `qos`, `btcoex`, `verbose`, `pio`, and `allhwsupport` tune firmware selection, transfer mode, crypto, QoS, Bluetooth coexistence, logging, and hardware overlap behavior.
- Device ID tables: `b43_bcma_tbl` and `b43_ssb_tbl` bind supported BCMA/SSB 802.11 core revisions.
- Rate/channel tables: `__b43_ratetable`, `b43_2ghz_chantable`, `b43_5ghz_nphy_chantable`, limited variants, and `ieee80211_supported_band` instances are installed into `hw->wiphy->bands`.
- `b43_hw_ops` is the mac80211 operation table. Key callbacks include `.tx`, `.conf_tx`, `.add_interface`, `.remove_interface`, `.config`, `.bss_info_changed`, `.configure_filter`, `.set_key`, `.update_tkip_key`, `.start`, `.stop`, scan notifiers, survey reporting, and rfkill polling.
- Firmware helpers: `b43_do_request_fw`, `b43_try_request_fw`, `b43_upload_microcode`, `b43_upload_initvals`, and `b43_upload_initvals_band` choose, validate, upload, and report firmware/initial value blobs.
- MMIO/SHM helpers: `b43_shm_read16/32`, `b43_shm_write16/32`, `b43_hf_read`, `b43_hf_write`, `b43_tsf_read`, and `b43_tsf_write` abstract firmware shared memory, host flags, and TSF registers.
- Lifecycle helpers: `b43_wireless_core_attach`, `b43_wireless_core_init`, `b43_wireless_core_start`, `b43_wireless_core_stop`, `b43_wireless_core_exit`, `b43_one_core_attach`, and `b43_one_core_detach`.
- Runtime state lives primarily in `struct b43_wl`, `struct b43_wldev`, `struct b43_phy`, `struct b43_firmware`, per-key state in `dev->key[]`, and per-queue software queues in `wl->tx_queue[]`.

## Control Flow

Module initialization runs `b43_init()`: debugfs is initialized, SDIO support is initialized, then BCMA and SSB drivers are registered according to configuration. Probing through `b43_bcma_probe()` or `b43_ssb_probe()` creates a `b43_bus_dev`, allocates an `ieee80211_hw` via `b43_wireless_init()`, attaches one wireless core with `b43_one_core_attach()`, and schedules `b43_request_firmware()`.

Core attach is information-gathering only. `b43_wireless_core_attach()` powers the bus, guesses band support, resets the core, reads PHY/radio versioning, allocates PHY-specific ops through `b43_phy_allocate()`, validates chip access, sets supported bands, initializes restart work, powers the device down, and leaves runtime initialization for start.

Firmware loading first tries proprietary files, then open-source files. `b43_try_request_fw()` selects ucode, optional PCM, initvals, and band-switch initvals by core revision and PHY type. `b43_do_request_fw()` builds the firmware path, requests the blob, validates the b43 firmware header, and caches the result. On success, `b43_request_firmware()` registers the mac80211 hardware and LEDs/RNG.

Starting through `b43_op_start()` clears old runtime state, initializes QoS defaults, then calls `b43_wireless_core_init()` and `b43_wireless_core_start()`. Core init powers the bus, resets structures, prepares PHY hardware, uploads firmware/initvals, initializes chip state, chooses DMA or PIO, initializes QoS, Bluetooth coexistence, MAC address templates, and key memory, then marks the device initialized. Core start drains stale TX status, requests IRQs or SDIO IRQs, wakes queues, enables the MAC, restores the IRQ mask, schedules periodic work, and initializes LEDs.

Packet transmit enters `b43_op_tx()`, which queues the skb into the mac80211 queue mapping and schedules `b43_tx_work()`. The worker runs under `wl->mutex`, sends each queued skb using PIO or DMA, stops queues on `-ENOSPC`, and frees failed packets.

Interrupt handling is split. Non-SDIO top half `b43_interrupt_handler()` takes `hardirq_lock`, calls `b43_do_interrupt()` to read/ack reasons and disable device IRQs, then wakes the threaded handler. `b43_interrupt_thread_handler()` takes `wl->mutex` and calls `b43_do_interrupt_thread()`, which handles firmware debug, TBTT/ATIM/PMQ/beacon/noise events, RX completion, TX status, fatal DMA fallback to PIO, PHY TX error restart, and finally re-enables interrupts.

Stopping through `b43_op_stop()` cancels beacon work, stops the core, exits initialized state, and cancels TX power adjustment work. `b43_wireless_core_stop()` cancels periodic/TX work, disables IRQs, frees IRQs, drains software TX queues, suspends the MAC, and stops LEDs. `b43_wireless_core_exit()` stops firmware PSM, frees DMA/PIO resources, exits the PHY/chip, frees current beacon, disables the device, and powers down the bus.

## Dependencies

- Linux module, firmware, workqueue, hwrng, DMA, skb, unaligned access, etherdevice, and delay APIs.
- mac80211/cfg80211 APIs through `ieee80211_hw`, `ieee80211_ops`, `ieee80211_register_hw`, queue work, beacon generation, key setup, survey reporting, and channel/rate structures.
- Bus layers through BCMA, SSB, and SDIO helpers selected by `CONFIG_B43_BCMA`, `CONFIG_B43_SSB`, and `CONFIG_B43_SDIO`.
- b43 internal headers: `b43.h`, `main.h`, `debugfs.h`, `phy_common.h`, `phy_g.h`, `phy_n.h`, `dma.h`, `pio.h`, `sysfs.h`, `xmit.h`, `lo.h`, and `sdio.h`.
- PHY-specific operation tables are not implemented here but are called through `dev->phy.ops`.

## Integration Points

- Exposes b43 as a mac80211 hardware driver via `ieee80211_alloc_hw()` and `b43_hw_ops`.
- Integrates with firmware infrastructure via `request_firmware()`, `request_firmware_nowait()`, firmware header validation, and module firmware declarations.
- Integrates with hardware buses through `bcma_driver_register()`/`ssb_driver_register()`, bus power control, IRQ routing, core reset, and GPIO control.
- Integrates with DMA/PIO engines through `b43_dma_init/free/tx/rx` and `b43_pio_init/free/tx/rx`.
- Uses shared memory host flags and template RAM as the boundary with firmware for channel state, QoS, crypto keys, beacon templates, retry limits, rates, and firmware capabilities.
- Uses `b43_controller_restart()` work to recover from firmware panic, watchdog failure, PHY TX errors, and fatal DMA errors.

## Risks

- This file has dense state transitions with multiple locks: `wl->mutex`, `hardirq_lock`, `beacon_lock`, workqueue cancellation, and IRQ teardown. Reordering can deadlock or re-enable interrupts during shutdown.
- Firmware selection is revision- and PHY-type-specific. Missing or mismatched entries cause `-EOPNOTSUPP`, failed device registration, or format errors.
- `b43_op_config()` dereferences `wl->current_dev` before taking the mutex, so callers must only invoke it when current device state is valid.
- Several TODO/FIXME areas are explicitly incomplete: power-saving policy, AP PMQ behavior, some channel-width bits, Bluetooth coexistence disable, and comments around firmware caching.
- Hardware register writes often require flush reads and MAC suspension. Calling helpers without respecting those requirements can produce races with firmware or stale MMIO state.
- DMA fatal errors force fallback to PIO and restart; this is recovery behavior but changes transfer mode at runtime.
- Some remove paths return early if firmware never loaded, which must be considered when reasoning about resource ownership.

## Test/Build Signals

- Build coverage depends heavily on Kconfig combinations: `CONFIG_B43_BCMA`, `CONFIG_B43_SSB`, `CONFIG_B43_SDIO`, `CONFIG_B43_PHY_*`, `CONFIG_B43_HWRNG`, `CONFIG_B43_LEDS`, and debug options.
- Useful compile checks include building the b43 module with both BCMA and SSB enabled and with AC PHY enabled, because `main.c` references AC firmware names, AC PHY type acceptance, and AC-specific reset behavior.
- Runtime success signals include firmware load messages, `ieee80211_register_hw()` success, chip validation success, "Chip initialized", "Wireless interface started", successful IRQ request, and nonzero supported bands.
- Runtime failure signals include "Microcode not responding", "Initial Values Firmware file-format error", unsupported PHY/radio messages, failed chip access validation, fatal DMA error fallback, firmware watchdog death, and controller restart failures.
