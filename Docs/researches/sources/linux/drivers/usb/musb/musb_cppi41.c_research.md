# Research: sources/linux/drivers/usb/musb/musb_cppi41.c

## Purpose
This file implements the MUSB CPPI 4.1 DMA controller backend using the Linux DMA engine. It allocates per-endpoint TX/RX DMA channels from devicetree names, programs slave transfers, handles DMA callbacks, applies AM335x/DA8xx workarounds, updates MUSB endpoint state on completion, and exports create/destroy functions for platform glue.

## Important APIs and Data Structures
The primary object is `struct cppi41_dma_controller`, which embeds `struct dma_controller`, owns TX/RX `struct cppi41_dma_channel` arrays, tracks early-TX polling, and stores mode/autoreq/teardown register state. The MUSB DMA vtable callbacks are `cppi41_dma_channel_allocate()`, `cppi41_dma_channel_release()`, `cppi41_dma_channel_program()`, `cppi41_dma_channel_abort()`, and `cppi41_is_compatible()`. Exported lifecycle APIs are `cppi41_dma_controller_create()` and `cppi41_dma_controller_destroy()`.

## Control Flow
Creation validates devicetree availability, allocates the controller and channel arrays, chooses DA8xx or generic register layout from MUSB quirks, sets DMA vtable callbacks, and requests DMA channels named like `txN` or `rxN`. Programming a channel records buffer, length, packet size, and ZLP policy, configures transparent or RNDIS mode and auto-request registers, submits a DMA engine descriptor, saves RX toggle state, and issues pending work. DMA callbacks compute transferred bytes from residue, restore RX toggle if needed, either complete the MUSB transfer or program the next packet-sized segment, and work around early TX completion by polling or hrtimer rechecks until the TX FIFO is empty. Abort disables endpoint DMA, stops autoreq, drains/flushes FIFOs where needed, tears down DMA, and returns the channel to free.

## Dependencies
The file depends on DMA engine APIs, platform/OF DMA channel naming, MUSB core and trace APIs, `cppi_dma.h`, endpoint register constants, high-resolution timers, and platform quirk bits such as `MUSB_DA8XX`.

## Integration Points
DA8xx and DSPS glue call `cppi41_dma_controller_create()` through their `dma_init` platform op and destroy through `cppi41_dma_controller_destroy()`. Completion calls `musb_dma_completion()` to re-enter generic host/gadget endpoint handlers. Platform-specific `dma_callback` hooks acknowledge wrapper-level DMA interrupts.

## Risks
Several hardware advisories shape behavior: RX toggle restoration, packet-sized segmentation, early TX completion polling, DA8xx teardown delay, and device-RX incompatibility. DMA channel naming must match devicetree exactly. The completion callback runs under MUSB locking and must avoid racing abort/release. Incorrect mode/autoreq programming can leave endpoints requesting packets or generating ZLPs at the wrong time.

## Test and Build Signals
Build signals include `CONFIG_USB_TI_CPPI41_DMA`, DMA engine support, and exported symbols resolving for glue drivers. Runtime signals include successful `dma_request_chan()` for all configured `txN`/`rxN` names, trace events for allocation/config/continuation/done/abort, correct transfer lengths after segmented transfers, no stuck entries in the early-TX list, and clean channel teardown on remove or abort.
