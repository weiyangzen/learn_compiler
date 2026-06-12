# Research: sources/linux/drivers/rapidio/devices/Makefile

## Purpose
This Makefile builds RapidIO endpoint/controller device drivers. For this subset it assembles the Tsi721 mport driver and the generic RapidIO mport character device.

## Important APIs and Data Structures
- `obj-$(CONFIG_RAPIDIO_TSI721) += tsi721_mport.o` declares a composite Tsi721 object.
- `tsi721_mport-y := tsi721.o` makes the base PCI mport driver mandatory when Tsi721 is enabled.
- `tsi721_mport-$(CONFIG_RAPIDIO_DMA_ENGINE) += tsi721_dma.o` conditionally adds DMAEngine support to the same composite object.
- `obj-$(CONFIG_RAPIDIO_MPORT_CDEV) += rio_mport_cdev.o` builds the generic user-space mport character device.

## Control Flow
Kbuild includes this directory only when the parent RapidIO Makefile recurses into `devices/`. The Tsi721 target is assembled from `tsi721.o` plus `tsi721_dma.o` when DMAEngine integration is configured. The cdev driver is independent of Tsi721 and can be built for any RapidIO mport provider.

## Dependencies
This file depends on `CONFIG_RAPIDIO_TSI721`, `CONFIG_RAPIDIO_DMA_ENGINE`, and `CONFIG_RAPIDIO_MPORT_CDEV`. Source-level dependencies are provided by the RapidIO core, PCI, DMAEngine, and Linux character-device APIs as selected by Kconfig.

## Integration Points
The composite-object layout lets `tsi721.c` call `tsi721_register_dma()`, `tsi721_unregister_dma()`, and `tsi721_dma_stop_all()` when `tsi721_dma.o` is present, with no separate module boundary. The cdev object registers a class interface against `rio_mport_class`, so it attaches to mports registered by drivers such as Tsi721.

## Risks
- DMA support is compiled into the Tsi721 module only when `RAPIDIO_DMA_ENGINE` is set; otherwise the header provides no-op fallbacks.
- `rio_mport_cdev.o` is not tied to a specific hardware driver, so it can build even when no usable mport provider is configured.
- Any object-name drift between this Makefile and source files would break module construction.

## Test and Build Signals
Build tests should cover `RAPIDIO_TSI721=y/m` with and without `RAPIDIO_DMA_ENGINE`, verifying whether `tsi721_dma.o` participates. `RAPIDIO_MPORT_CDEV=y/m` should produce the cdev driver and resolve RapidIO class-interface symbols from the core.
