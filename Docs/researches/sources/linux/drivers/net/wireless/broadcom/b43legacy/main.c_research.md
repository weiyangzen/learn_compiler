# Research: sources/linux/drivers/net/wireless/broadcom/b43legacy/main.c

## Purpose
`main.c` is the b43legacy driver core. It registers the SSB driver and mac80211 hardware, manages firmware loading, core attach/detach, chip initialization, interrupt handling, TX work, mac80211 callbacks, PHY-mode switching, periodic maintenance, suspend/resume, and controller restart.

## Important APIs and Data Structures
- Module parameters control PIO selection, bad-frames preemption, and firmware path postfix.
- SSB matching uses `b43legacy_ssb_tbl`; mac80211 operation callbacks are collected in `b43legacy_hw_ops`.
- Shared channel/rate tables define 2.4 GHz B-PHY and G-PHY support.
- Public helpers include SHM read/write, hostflags read/write, TSF read/write, dummy transmission, core reset, MAC suspend/enable, and controller restart.
- Core lifecycle functions include wireless init/exit, one-core attach/detach, wireless core attach/init/start/stop/exit, chip init/exit, and firmware request/upload.
- Work/tasklet handlers include firmware load work, TX work, beacon update work, periodic work, interrupt tasklet, and restart work.

## Control Flow
Module init creates debugfs and registers an SSB driver. Probe allocates or reuses a shared `struct b43legacy_wl`, attaches an SSB wireless core, creates debugfs entries, and schedules firmware loading. Firmware work selects firmware names from core revision and PHY type, validates firmware headers, loads ucode/PCM/initvals, and registers the mac80211 hardware.

mac80211 `start` initializes and starts the current core. Core initialization powers the SSB bus, resets the wireless core, allocates PHY calibration state, initializes TSSI tables, calibrates PHY, uploads microcode and initvals, configures GPIO/radio/SHM/rate memory/security/RNG, initializes DMA or PIO, wakes queues, marks status initialized, and initializes LEDs. Core start drains stale TX status, requests the IRQ, wakes queues, enables the MAC, unmasks IRQs, and starts periodic work. Stop masks and synchronizes IRQs, cancels work, drains software TX queues, suspends the MAC, and frees the IRQ. Exit stops firmware PSM, tears down LED/RNG/PIO/DMA/chip/radio/analog state, frees calibration state and beacon SKB, disables the SSB device, and powers down the bus.

The interrupt top half reads and masks IRQ reasons, acknowledges generic and DMA reasons, disables IRQs, stores state, and schedules the tasklet. The tasklet handles MAC/PHY/DMA errors, restarts on fatal errors, dispatches TBTT/ATIM/beacon/PMQ/noise events, processes RX through PIO or DMA rings, handles TX status, and unmasks IRQs.

TX from mac80211 enqueues SKBs by queue mapping and schedules `b43legacy_tx_work()`, which drains software queues into PIO or DMA until backend space runs out. Configuration callbacks update retry limits, PHY mode/channel, TX power, radio state, BSSID/beacon/basic-rate/slot timing/filter state, and survey/noise reporting.

## Dependencies
This file depends on Linux module, firmware, workqueue, SKB, DMA mapping, unaligned access, mac80211, SSB, and local b43legacy headers for debugfs, PHY, DMA, PIO, sysfs, xmit, radio, and rfkill. It also depends on firmware files under the `b43legacy` firmware namespace.

## Integration Points
`main.c` is the integration point for every b43legacy subsystem. It calls DMA/PIO backends for data flow, xmit helpers for PLCP/rate mappings and RX/TX status, PHY/radio functions for calibration and channel/power changes, debugfs lifecycle hooks, LED lifecycle hooks, RF-kill polling, hwrng registration, SSB device registration, and mac80211 registration/callbacks.

## Risks
This file has the highest concurrency risk: `wl->mutex`, `wl->irq_lock`, tasklets, IRQ handlers, workqueues, and mac80211 callbacks interact across lifecycle transitions. Firmware loading is asynchronous but blocks within the request helper for ucode completion. Hardware programming order is strict during reset, microcode upload, initvals, MAC suspend/enable, and IRQ masking. Error unwinds must free calibration, firmware, DMA/PIO, GPIO, and radio state in the right order. PHY/radio support is deliberately narrow and rejects unsupported revisions.

## Test/Build Signals
Build should produce the `b43legacy` module with selected optional objects and no unresolved mac80211/SSB references. Runtime signals include successful SSB probe, firmware request and version print, `ieee80211_register_hw()` success, clean `start`/`stop`, working TX/RX via selected transfer mode, valid RF-kill polling, periodic noise updates, clean suspend/resume, and controller restart after injected or real fatal errors.
