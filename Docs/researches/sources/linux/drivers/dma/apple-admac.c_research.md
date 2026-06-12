# Research: sources/linux/drivers/dma/apple-admac.c

## Purpose
This file implements the dmaengine driver for Apple's ADMAC audio DMA controller. It is specialized around cyclic audio-style transfers, manages a tiny hardware descriptor/report ring per channel, allocates per-channel SRAM carveouts, and exposes fixed-direction DMA channels to audio clients through dmaengine and OF DMA translation.

## Important APIs and data structures
- `struct admac_data`: controller-global state with the dmaengine device, MMIO base, reset control, IRQ selection, SRAM allocation bookkeeping, and flexible array of channels.
- `struct admac_chan`: per-channel state including a raw `dma_chan`, tasklet, fixed hardware channel number, list-based submission tracking, current cyclic transaction, pending callback count, and per-channel SRAM carveout.
- `struct admac_tx`: software descriptor for a cyclic transaction, holding buffer bounds, period size, submitted/reclaimed progress, and the dmaengine descriptor header.
- SRAM helpers: `admac_alloc_sram_carveout()` and `admac_free_sram_carveout()` manage controller SRAM in fixed 2 KiB blocks, serialized by `cache_alloc_lock`.
- dmaengine hooks: `admac_prep_dma_cyclic()`, `admac_tx_submit()`, `admac_issue_pending()`, `admac_tx_status()`, `admac_device_config()`, `admac_pause()`, `admac_resume()`, `admac_terminate_all()`, and `admac_synchronize()`.
- IRQ/tasklet path: `admac_interrupt()`, `admac_handle_chan_int()`, `admac_handle_status_desc_done()`, `admac_handle_status_err()`, and `admac_chan_tasklet()`.

## Control flow
`admac_probe()` reads the `dma-channels` property, allocates a flexible `admac_data`, picks one of up to four IRQ outputs, maps registers, acquires the optional reset control, initializes the dmaengine capability set (`DMA_PRIVATE` and `DMA_CYCLIC`), creates all channel objects, resets the hardware, requests the shared IRQ, registers the dmaengine device, and finally registers an OF DMA controller.

Channel setup is lazy. `admac_alloc_chan_resources()` initializes cookies and reserves one SRAM carveout matching the channel's hardwired direction, then writes that carveout into the channel register. `admac_free_chan_resources()` terminates any running work, synchronizes the tasklet, and returns the carveout.

Client work is expected to be cyclic. `admac_prep_dma_cyclic()` validates the requested direction against the channel number, allocates an `admac_tx`, and initializes buffer/period accounting. `admac_tx_submit()` queues it on the channel's submitted list. `admac_issue_pending()` moves submitted descriptors to the issued list and, if the channel is idle, picks the first one as `current_tx`, resets the descriptor/report rings, writes the first descriptor immediately, starts the hardware channel, and backfills remaining descriptor slots.

Interrupt handling is split. The hard IRQ reads TX/RX/global interrupt state registers, dispatches per-channel causes, acknowledges descriptor-done or error bits, and schedules the per-channel tasklet when period reports were consumed. The tasklet snapshots `nperiod_acks` and invokes the dmaengine callback once per completed period. Residue reporting for the active cyclic transfer is derived from hardware report-ring occupancy plus a double-read of the residue register.

## Dependencies
- Linux dmaengine core, but not `virt-dma`; the driver maintains its own simple submitted/issued/current lists.
- OF DMA translation (`of_dma_controller_register`) so clients can reference channels from device tree.
- Reset controller framework for controller reset/rearm.
- Raw MMIO register access and tasklets for split interrupt/completion handling.

## Integration points
- Registers a `platform_driver` named `apple-admac` with OF matches `apple,t8103-admac` and `apple,admac`.
- Exposes dmaengine channels whose transfer direction is fixed by channel parity: even channels are `DMA_MEM_TO_DEV`, odd channels are `DMA_DEV_TO_MEM`.
- Configures per-channel bus width and frame semantics from `dma_slave_config`, which is important for audio peripherals using multi-word frames.

## Risks
- The driver is effectively cyclic-only; there is no support for general scatter-gather slave transactions or memcpy-style DMA.
- Residue calculation relies on nuanced double reads of ring and residue registers. If hardware semantics differ across SoCs, residue reporting could be wrong without obviously breaking transfers.
- Error handling mostly clears ring error bits and may mask error interrupts if the cause is unknown, which can hide repeat failures after the first unexpected condition.
- Completion callbacks are generated once per acknowledged period, so bad `nperiod_acks` accounting would surface as duplicate or missing period notifications.
- SRAM carveouts are limited and globally shared per TX/RX cache; heavy channel use can fail with `-EBUSY` even if the DMA controller itself has free channels.

## Test/build signals
- Build-time signals include `module_platform_driver(apple_admac_driver)` and registration of a dmaengine device with cyclic support only.
- Runtime success signals are successful reset, IRQ registration, dmaengine registration, OF DMA controller registration, and successful SRAM carveout programming in `admac_alloc_chan_resources()`.
- Error signals include `no usable interrupt`, invalid `dma-channels`, out-of-bounds OF DMA channel requests, and ring error logs from `admac_handle_status_err()`.
