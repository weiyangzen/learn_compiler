# Research: sources/linux/drivers/net/wireless/ath/ath5k/base.c

## Purpose

This file is the main ath5k mac80211 runtime implementation. It owns module parameters, chip-name reporting, channel/rate table setup, VIF/BSSID mask management, descriptor and skb pool allocation, RX/TX queue operation, beacon handling, interrupt dispatch, calibration scheduling, device start/stop/reset, hardware registration, and final deinitialization.

## Important APIs/Data Structures

- Public entry points from this file include `ath5k_init_ah()`, `ath5k_deinit_ah()`, `ath5k_start()`, `ath5k_stop()`, `ath5k_chan_set()`, `ath5k_tx_queue()`, `ath5k_beacon_update()`, `ath5k_beacon_config()`, `ath5k_beacon_update_timers()`, `ath5k_any_vif_assoc()`, `ath5k_set_beacon_filter()`, and `_ath5k_printk()`.
- `ath5k_rates[]` defines the mac80211 rate table mapped to ath5k hardware rate codes.
- `srev_names[]` maps MAC/radio revision constants to user-facing chip names.
- `struct ath5k_buf`, `struct ath5k_txq`, descriptor rings, `ah->rxbuf`, `ah->txbuf`, `ah->bcbuf`, and per-queue locks implement DMA buffer ownership.
- Module parameters `nohwcrypt`, `fastchanswitch`, and `no_hw_rfkill_switch` alter crypto, reset, and rfkill behavior.

## Control Flow

- `ath5k_init_ah()` sets mac80211 hardware capabilities, initializes locks and common bus operations, requests the IRQ, calls `ath5k_hw_init()`, then runs `ath5k_init()` to allocate descriptors, set up queues/tasklets/work, read the permanent MAC, initialize regulatory state, register mac80211 hardware, LEDs, sysfs, and debugfs.
- `ath5k_start()` stops any stale state, sets the current channel and interrupt mask, resets the hardware, starts rfkill if enabled, clears key cache entries, and starts TX-completion polling.
- `ath5k_reset()` disables interrupts, kills tasklets, disables ANI, drains TX buffers, stops RX/PCU/DMA, performs hardware reset, restarts RX, restores ANI, resets calibration/survey state, configures beacons, and wakes mac80211 queues.
- RX flow starts in `ath5k_intr()`, schedules `ath5k_tasklet_rx()`, processes completed descriptors through `ah_proc_rx_desc`, filters/status-counts frames, swaps in a fresh skb, fills `ieee80211_rx_status`, handles IBSS beacon TSF fixes, and submits frames to `ieee80211_rx()`.
- TX flow begins in `ath5k_tx_queue()`, pads headers, pulls a free `ath5k_buf`, maps DMA, builds hardware descriptors, links the descriptor into the hardware queue, and starts DMA. TX interrupts schedule `ath5k_tasklet_tx()`, which calls `ath5k_tx_processq()` and returns status through `ieee80211_tx_status_skb()`.
- Beacon flow configures a hardware beacon queue plus CAB queue, updates beacon skb content, sends AP/mesh beacons on SWBA, uses VEOL for IBSS where supported, and maintains beacon timers relative to TSF.
- `ath5k_stop()` and `ath5k_deinit_ah()` shut down queues, tasklets, delayed work, rfkill, mac80211 registration, descriptors, LEDs, sysfs, hardware state, and IRQs in staged order.

## Dependencies

- mac80211/cfg80211 provide hardware registration, channels, rates, VIF iteration, TX/RX status APIs, beacon generation, queues, and regulatory callbacks.
- Hardware modules behind `ath5k.h` provide reset, DMA, descriptor, queue, PCU, PHY, ANI, EEPROM, key cache, GPIO/rfkill, LED, and register operations.
- Local headers `base.h`, `reg.h`, `debug.h`, `ani.h`, `ath5k.h`, `trace.h`, and `../regd.h` supply shared structures, register definitions, tracing, debug, and regulatory behavior.
- Linux DMA, IRQ, tasklet, workqueue, module parameter, unaligned access, and skb APIs are used throughout.

## Integration Points

- Bus-specific probe code is expected to allocate `ieee80211_hw`, fill `struct ath5k_hw`, then call `ath5k_init_ah()` with `ath_bus_ops`.
- `desc.c` is called through `ah_setup_tx_desc`, `ah_proc_tx_desc`, and `ah_proc_rx_desc`, so descriptor format decisions are opaque to most of this file.
- mac80211 operation callbacks elsewhere in ath5k call these functions for start/stop, channel changes, TX, beacon updates, filters, and association state.
- Debug support in `debug.c` reads queues, buffers, registers, ANI state, and can schedule resets or toggle queues.
- Regulatory initialization uses EEPROM regdomain values from attach/EEPROM and `ath_regd_init()`.

## Risks

- RX/TX ring management is concurrency-sensitive: tasklets, IRQ masking, DMA ownership, and list movement must preserve the self-linked RX descriptor invariant and the "keep last TX descriptor" race workaround.
- Reset sequencing is delicate because it coordinates interrupts, tasklets, DMA, PCU, ANI, calibration timers, survey counters, beacons, and mac80211 queues.
- `ath5k_start()` sets `ATH_STAT_STARTED` and schedules TX polling after the reset attempt even if `ret` is nonzero, which is worth reviewing if failures are observed.
- Beacon timing has many mode-specific paths for AP, mesh, IBSS, multi-BSS staggering, and TSF synchronization; small changes can break beacon cadence.
- Header padding is added before TX and removed on completion; error paths must avoid returning padded frames or leaking mapped buffers.
- Debug and runtime operations share live state; debug-triggered queue stop/start or reset can interact with normal operation.

## Test/Build Signals

- Build signal: compile with `CONFIG_ATH5K_DEBUG`, tracing, mesh support on/off, and normal PCI/AHB variants to cover conditional paths.
- Runtime signal: `ieee80211_register_hw()` success, chip revision logs, and visible wlan interface creation validate initialization.
- RX/TX signal: successful packet exchange with ACK status, stable queue wake/stop behavior, and non-growing stuck queue counters validate descriptor and tasklet flows.
- Beacon signal: AP, mesh, and IBSS operation should show stable beacon transmission without repeated `missed consecutive beacons` or reset work.
- Failure signal: kernel logs for `can't reset hardware`, `can't start recv logic`, DMA mapping failures, RX descriptor errors, or TX queue stuck events point to the main failure domains in this file.
