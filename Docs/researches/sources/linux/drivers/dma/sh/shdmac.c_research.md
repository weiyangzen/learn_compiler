# Research: sources/linux/drivers/dma/sh/shdmac.c

## Purpose
This file implements the Renesas SuperH DMA Engine driver on top of the generic SHDMA base library. It translates SH-DMAE platform data and hardware register semantics into `shdma_ops`, manages controller reset and NMI/error recovery, and exposes DMAengine memcpy and slave DMA services.

## Important APIs/Data Structures
- Private state comes from `shdma.h`: `struct sh_dmae_device`, `struct sh_dmae_chan`, and `struct sh_dmae_desc`.
- The central integration object is `static const struct shdma_ops sh_dmae_shdma_ops`, which connects SH-DMAE register operations to `shdma-base.c`.
- Register helpers include `sh_dmae_writel/readl`, `dmaor_read/write`, `chcr_read/write`, and `channel_clear()`.
- Key controller hooks are `sh_dmae_start_xfer`, `sh_dmae_channel_busy`, `sh_dmae_setup_xfer`, `sh_dmae_set_slave`, `sh_dmae_desc_setup`, `sh_dmae_halt`, `sh_dmae_chan_irq`, `sh_dmae_desc_completed`, `sh_dmae_get_partial`, and `sh_dmae_embedded_desc`.
- Probe wires runtime/system PM handlers, NMI notifier registration, DMAengine capabilities, and channel IRQ probing.

## Control Flow
- Module init registers an NMI die notifier and then probes the platform driver once via `platform_driver_probe()`.
- Probe fetches platform data or OF match data, maps channel and optional DMARS resources, configures DMAengine capabilities and copy alignment, initializes the generic SHDMA base with `shdma_init()`, enables runtime PM, adds the device to an RCU-protected global list for NMI scans, resets the controller, requests error IRQs and channel IRQs, drops the runtime PM usage count, and finally registers the DMAengine device.
- Each channel is created by `sh_dmae_chan_probe()`, which allocates a `sh_dmae_chan`, sets maximum transfer length, initializes the generic `shdma_chan`, assigns its MMIO base and IRQ identity string, and asks the base library to install the threaded IRQ handler.
- At runtime, `shdma-base.c` calls into SH-DMAE hooks. `sh_dmae_setup_xfer()` selects either a slave configuration (DMARS + CHCR programming) or default memcpy mode. `sh_dmae_desc_setup()` clamps transfer length to the controller maximum and fills SAR/DAR/TCR. `sh_dmae_start_xfer()` writes registers and sets CHCR enable/interrupt bits.
- Completion is two-stage: top-half IRQ `sh_dmae_chan_irq()` checks TE, halts the channel, and tells the base layer to wake the thread. The shared thread then uses `sh_dmae_desc_completed()` and queue metadata to mark descriptors complete and schedule the next transfer.
- Error recovery is controller-wide. `sh_dmae_err()` reacts to DMAOR address errors; NMI handling scans all registered controllers and calls `sh_dmae_reset()` on those with NMIF set. Reset stops DMAOR, flushes all SHDMA queues through `shdma_reset()`, and reinitializes the hardware with `sh_dmae_rst()`.
- Runtime and system resume paths reprogram DMAOR and then restore active channel CHCR/DMARS state or default memcpy configuration for allocated channels.

## Dependencies
- Generic SHDMA library via `shdma.h` and exported helpers from `shdma-base.c`.
- Platform data / DT match data from the SH DMA public headers.
- Runtime PM, interrupt, RCU list, notifier, and die/NMI infrastructure.
- Standard DMAengine core and local `../dmaengine.h`.

## Integration Points
- Relies on `shdma_init()` to expose the DMAengine surface and to own descriptor queuing semantics.
- Uses platform resource layout and `struct sh_dmae_pdata` to discover channel offsets, DMARS placement, CHCLR behavior, IRQ topology, supported transfer sizes, and slave routing metadata.
- OF and non-OF configurations share the same low-level code but use different slave lookup semantics in `dmae_find_slave()`.
- The NMI notifier integration is unusual for a DMA driver and ties this file into architecture-wide fatal error handling.

## Risks
- Error and NMI recovery reset the entire controller because the hardware cannot identify which channel triggered the fault; that broad recovery scope can abort unrelated transfers.
- IRQ topology handling is complex because one resource can represent shared, ranged, or per-channel IRQs; mistakes in platform resources can silently misroute interrupts.
- PM restore logic only replays channel setup for channels with allocated descriptors; if clients expect deeper state retention, they depend on higher layers to resubmit work.
- The global RCU list and notifier path require careful lifetime handling; probe/remove do use `synchronize_rcu()`, but bugs here would be severe.
- The driver inherits all queueing semantics from `shdma-base.c`, so subtle descriptor issues can surface here as hardware misprogramming rather than obvious list bugs.

## Test/Build Signals
- Built through explicit `module_init(sh_dmae_init)` / `module_exit(sh_dmae_exit)`, not `module_platform_driver`.
- Probe validates platform data, resource mapping, runtime PM bring-up, controller reset, IRQ registration, and DMAengine registration.
- Runtime diagnostics include notices for excessive channel counts, warnings for DMAOR latch/reset failures, errors on IRQ request failure, and debug traces around queueing and completion.
