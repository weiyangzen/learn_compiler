# Research: sources/linux/drivers/dma/mcf-edma-main.c

## Purpose
This file is the ColdFire-specific front-end for Freescale eDMA. It adapts the generic `fsl-edma-common` support to the ColdFire platform by wiring platform data, interrupt topology, register endianness, channel setup, and dmaengine registration for a 64-channel controller.

## Important APIs/data structures
- `struct fsl_edma_engine`: controller-wide state allocated with flexible array storage for channels.
- `struct fsl_edma_chan`: per-channel state initialized in the probe loop.
- `struct mcf_edma_platform_data`: required platform data source for `dma_channels`, slave map, and filter metadata.
- `struct fsl_edma_drvdata mcf_data`: advertises `FSL_EDMA_DRV_EDMA64` and the IRQ setup callback.
- Exported API `mcf_edma_filter_fn()`: matches channels by `srcid` for client filtering.
- Generic helpers from `fsl-edma-common.h`: `fsl_edma_setup_regs`, `fsl_edma_tx_chan_handler`, `fsl_edma_err_chan_handler`, `fsl_edma_alloc_chan_resources`, `fsl_edma_prep_slave_sg`, `fsl_edma_prep_dma_cyclic`, and related dmaengine methods.

## Control flow
- `mcf_edma_probe()` requires platform data, chooses the channel count, allocates `struct fsl_edma_engine`, maps MMIO, initializes all virtual channels, clears pending interrupts, installs IRQs, populates dmaengine capability/method tables, registers the async device, and finally enables round-robin arbitration through `regs->cr`.
- TX completion IRQs are handled by `mcf_edma_tx_handler()`, which reads the high/low interrupt bitmaps, acknowledges each active channel through `regs->cint`, and delegates per-channel completion to the common handler.
- Error IRQs are handled by `mcf_edma_err_handler()`, which scans `errl` and `errh`, disables offending requests, clears channel error state through `regs->cerr`, and either calls the generic error handler or marks `DMA_ERROR` directly for upper-half channels.
- `mcf_edma_irq_init()` and `mcf_edma_irq_free()` translate named platform IRQ resources into per-range request/free loops. The driver expects split interrupt ranges such as `edma-tx-00-15`, `edma-tx-16-55`, optional `edma-tx-56-63`, and optional `edma-err`.
- `mcf_edma_remove()` frees IRQs, cleans up virtual channels via `fsl_edma_cleanup_vchan()`, and unregisters the dmaengine device.

## Dependencies
- Linux dmaengine core and virt-dma style channel handling through the generic Freescale helpers.
- Platform data in `<linux/platform_data/dma-mcf-edma.h>`; this driver is not DT-driven.
- Register and channel logic from `fsl-edma-common.h`.
- Platform IRQ resources named in a ColdFire-specific way.

## Integration points
- Registers a `platform_driver` named `mcf-edma`.
- Exposes dmaengine capabilities `DMA_PRIVATE`, `DMA_SLAVE`, and `DMA_CYCLIC`.
- Installs dmaengine callbacks for slave configuration, SG/cyclic prep, pause/resume, terminate, status, and issue-pending using the shared Freescale implementation.
- Publishes `mcf_edma_filter_fn()` for board code or clients that map DMA requests to `srcid`.
- Consumes platform-provided slave maps via `dma_dev.filter.map` and `filter.mapcnt`.

## Risks
- Probe hard-fails when platform data is absent; there is no DT fallback path.
- `mcf_edma_irq_init()` aggregates `request_irq()` return values with bitwise OR, which can obscure which specific IRQ failed and may mix error codes.
- Error handling differs between lower and upper channel halves: upper-half errors only set `DMA_ERROR` rather than calling `fsl_edma_err_chan_handler()`, so recovery semantics are asymmetric.
- Optional IRQ resources are treated specially via `-ENXIO`; any other lookup failure is not tolerated.
- The driver assumes 64-channel register layout and big-endian access, so reuse outside the intended ColdFire variant would be unsafe.

## Test/build signals
- Build gating is implicit through the surrounding DMA subsystem and platform configuration rather than local Kconfig in this file.
- A successful build requires `fsl-edma-common` symbols and ColdFire platform data definitions.
- Runtime success signals are `dma_async_device_register()` succeeding and named IRQ resources being present.
- The file advertises memory-to-device and device-to-memory directions only, not memcpy, so smoke testing would typically come from slave DMA clients rather than `dmatest`.
