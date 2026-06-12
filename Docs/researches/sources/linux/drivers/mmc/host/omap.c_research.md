# Research: sources/linux/drivers/mmc/host/omap.c

## Purpose
`omap.c` is the legacy OMAP MMC controller driver for `mmci-omap`, covering OMAP1-style and early OMAP2-style controllers. It supports multiple logical MMC slots sharing one controller, platform-data-driven power/cover callbacks, optional GPIO switching between slots, DMA or PIO transfers, card cover polling, command abort handling, and clock gating.

## Important APIs and Data Structures
`struct mmc_omap_host` represents the shared controller: MMIO base, clocks, IRQ, DMA channels, current command/data/request, slot arbitration state, workqueue, timers, scatterlist iterator, feature flags, and platform data. `struct mmc_omap_slot` represents one exposed `mmc_host`, with per-slot voltage, bus mode, saved controller config, GPIOs, cover state, pending request, and slot platform data. `mmc_omap_ops` provides MMC core callbacks, and helper macros select controller families and register spacing.

## Control Flow
`mmc_omap_probe()` requires platform data, maps registers, requests clocks/DMA/IRQ, allocates a private workqueue, and calls `mmc_omap_new_slot()` for each platform slot. `mmc_omap_request()` either queues a request on a busy slot or selects the slot, enables the functional clock, prepares data, starts the command, and issues DMA if used. `mmc_omap_irq()` loops over status bits, services PIO FIFO reads/writes, records command/data errors, completes commands via `mmc_omap_cmd_done()`, and completes data via `mmc_omap_end_of_data()` or `mmc_omap_xfer_done()`. DMA completion and controller end-of-data synchronize through `brs_received` and `dma_done`. Requests with data stop commands queue `send_stop_work`; command timeouts queue abort work.

## Dependencies
The driver depends on legacy `omap_mmc_platform_data`, slot data callbacks, clocks named `ick` and `fck`, DMAengine channels `tx` and `rx`, platform IRQ/resources, GPIO descriptors for slot power/cover/switch lines, and MMC core helpers. Device tree matching is minimal (`ti,omap2420-mmc`) and still expects platform data.

## Integration Points
Each physical slot is registered as a separate MMC host but shares one `mmc_omap_host`; `mmc_omap_select_slot()` arbitrates access and can drive a GPIO slot switch. Platform callbacks handle power, bus mode, init/cleanup, and cover state. DMAengine is used when both channel and transfer constraints permit; otherwise the driver falls back to PIO with `sg_mapping_iter`. Sysfs attributes expose slot name and cover switch state when platform data supports them.

## Risks
The shared-controller, multi-slot design has complex locking and deferred request release paths. Transfer completion depends on ordering between DMA completion and block-ready/end-of-data interrupts. The command abort timer/workqueue path disables IRQs and sends controller aborts, so races with normal completion are a concern. Platform-data dependency limits DT-only portability. PIO transfer handles odd byte counts with 16-bit FIFO accesses, which requires careful scatterlist accounting. Cover polling can repeatedly queue work while a cover remains open.

## Test and Build Signals
Build coverage should include `CONFIG_MMC_OMAP`, DMAengine, GPIO, and legacy platform data. Probe requires non-null platform data and at least one slot; failures should be visible as `platform data missing`, `no slots`, DMA warnings, or clock/IRQ errors. Runtime validation should exercise all slots, slot switching, power callbacks, cover sysfs notifications, PIO fallback, DMA read/write, command timeout aborts, stop-command sequencing, and removal cleanup of workqueue, timers, IRQs, and DMA channels.
