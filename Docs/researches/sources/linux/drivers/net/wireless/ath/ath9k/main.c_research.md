# Research: sources/linux/drivers/net/wireless/ath/ath9k/main.c

## Purpose

`main.c` is the central mac80211 operations implementation for ath9k. It owns start/stop, TX submission, power-save transitions, hardware reset orchestration, interrupt top-half/tasklet processing, interface and station lifecycle, key management, BSS state changes, TSF operations, aggregation control, survey reporting, flushing, antenna selection, scan/offchannel/channel-context operations, and the exported `ath9k_ops` table.

## Important APIs and Data Structures

- `struct ieee80211_ops ath9k_ops` is the driver interface exposed to mac80211.
- Reset APIs include `ath_reset()`, `ath9k_queue_reset()`, `ath_reset_work()`, `ath_prepare_reset()`, `ath_complete_reset()`, and `ath_reset_internal()`.
- Interrupt APIs include `ath_isr()` and `ath9k_tasklet()`.
- Power-save APIs include `ath_ps_full_sleep()`, `ath9k_ps_wakeup()`, `ath9k_ps_restore()`, `ath9k_enable_ps()`, and `ath9k_disable_ps()`.
- mac80211 callbacks include `ath9k_start()`, `ath9k_stop()`, `ath9k_tx()`, `ath9k_config()`, `ath9k_configure_filter()`, station/key/BSS callbacks, AMPDU, survey, flush, antenna, scan, remain-on-channel, and channel-context callbacks.
- Per-station and per-interface private state comes from `struct ath_node` and `struct ath_vif` stored in mac80211 private areas.

## Control Flow

Start wakes the chip, locks the driver mutex, resets hardware on the initial channel, constructs the interrupt mask, enables MCI, clears `ATH_OP_INVALID`, completes RX/TX/beacon reset state, configures LED GPIO, resets crypto cache defaults, resets TSF, starts RNG, and restores power-save accounting.

The ISR validates device state and interrupt ownership, reads and masks ISR state, caches status under `intr_lock`, schedules beacon tasklet for SWBA, handles TX underrun trigger-level update and RXEOL mask adjustment, deals with TIM wakeups, kills interrupts for scheduled work, and schedules `intr_tq`. The tasklet wakes power, handles fatal/BB/GTT reset causes, updates power-save beacon flags, runs high/low priority RX tasklets, runs TX completion tasklets, handles generic timers and BT coexistence interrupts, then resumes interrupts.

Reset disables IRQ/tasklets, cancels work, stops ANI, disables interrupts, drains TX and RX in hardware-order-sensitive sequence, selects fast channel-change eligibility and calibration data, calls `ath9k_hw_reset()`, updates MCI TX power if needed, restarts receive/beacons/work/TX scheduling, reenables interrupts and queues, then re-enables tasklets and IRQ.

mac80211 operations mostly take `sc->mutex`, wake hardware, change driver/hardware state, then restore power-save. TX handles PM bit insertion and network-sleep wakeups before calling `ath_tx_start()`. Key deletion flushes pending PTK frames and defers hardware key-cache deletion if TX queues still reference a key. Flush waits for pending queues and drains or resets on timeout.

## Dependencies

This file depends on Linux/mac80211/cfg80211 APIs, `ath9k.h`, `btcoex.h`, TX/RX/beacon/channel-context/offchannel/P2P helpers, hardware reset and register APIs, common crypto/rate/channel helpers, DFS/survey helpers, dynamic ACK support, LED/RNG/WOW support, and numerous compile-time features such as channel context, WOW, TX99, and dynamic ACK.

## Integration Points

- `init.c` passes `ath9k_ops` to `ieee80211_alloc_hw()` and initializes tasklets/work items referenced here.
- `pci.c` registers `ath_isr()` as the IRQ handler.
- `mac.c` provides interrupt, queue, RX abort, and TX filter primitives.
- `recv.c` provides `ath_rx_tasklet()`, `ath_startrecv()`, `ath_stoprecv()`, and `ath_calcrxfilter()`.
- `link.c` provides ANI and health work started/stopped here.
- BT coexistence and MCI hooks are invoked from start, ISR/tasklet, config, and RSSI/update paths.

## Risks

- Reset and interrupt paths have tight locking and ordering requirements across IRQ disable, tasklets, `sc_pcu_lock`, power-save references, and mac80211 queue state.
- Power-save flags gate sleep transitions after TX ACKs, PS-Poll data, beacons, CAB frames, and ANI; mismatches can leave hardware awake or asleep at the wrong time.
- Key deletion must avoid clearing hardware key cache entries while queued frames still reference them.
- Channel-context and offchannel code mutates queues, TSF, beacon state, and pending scan/RoC timers; races here can break multi-channel operation.
- Many callbacks assume hardware is valid and awake after `ATH_OP_INVALID` checks; unplug/reset cases are high risk.

## Test and Build Signals

Build coverage should include default ath9k plus optional channel context, WOW, BT coexistence, TX99, dynamic ACK, DFS, and mesh combinations. Runtime signals include successful mac80211 registration/start/stop, interrupt processing without lost IRQs, reset recovery from fatal/hang events, TX/RX under power save, key install/delete under traffic, AMPDU setup/teardown, scan/remain-on-channel behavior, survey reporting, and clean suspend/resume or device removal.
