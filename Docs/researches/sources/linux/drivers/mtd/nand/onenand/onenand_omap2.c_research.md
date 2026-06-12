# Research: sources/linux/drivers/mtd/nand/onenand/onenand_omap2.c

## Purpose

`onenand_omap2.c` is the OMAP2/OMAP3 OneNAND platform glue. It maps the GPMC-connected OneNAND resource, provides OMAP-specific wait and optional DMA BufferRAM transfer hooks, programs GPMC/synchronous timing, registers the MTD device, and clears BufferRAM on shutdown for boot-ROM compatibility.

## Important APIs/Data Structures

The main runtime object is `struct omap2_onenand`, which embeds `struct mtd_info`, `struct onenand_chip`, GPMC chip-select state, physical base, optional interrupt GPIO, completions, and an optional DMA channel. Platform driver entry points are `omap2_onenand_probe()`, `omap2_onenand_remove()`, and `omap2_onenand_shutdown()`. Important hook implementations are `omap2_onenand_wait()`, `omap2_onenand_read_bufferram()`, `omap2_onenand_write_bufferram()`, `omap2_onenand_set_cfg()`, and `omap2_onenand_dma_transfer()`.

## Control Flow

Probe reads the `reg` property as the GPMC chip select, allocates the controller object, maps the OneNAND registers, optionally requests the interrupt GPIO and IRQ, optionally obtains a memcpy DMA channel, installs wait and BufferRAM hooks, and calls `onenand_scan()`. After scan, it derives the chip frequency from the OneNAND version, asks the OMAP GPMC layer for optimized timings, writes `SYS_CFG1`, registers the MTD device, and stores driver data. Runtime operations flow through generic OneNAND logic, which calls the OMAP wait hook for completion and the DMA-aware BufferRAM hooks for data movement. Remove unregisters through `onenand_release()`, releases DMA, and clears the BufferRAM area.

## Dependencies

The file depends on the OneNAND core, MTD partition registration, OMAP GPMC helpers, device tree parsing, GPIO descriptors, platform resources, DMAengine memcpy support, DMA mapping APIs, completions, IRQ handling, and raw I/O accessors.

## Integration Points

This driver is matched by `ti,omap2-onenand`. It integrates with `onenand_base.c` by providing selected `struct onenand_chip` hooks before scanning. It integrates with the OMAP GPMC timing layer through `gpmc_omap_onenand_set_timings()` and with MTD users through `mtd_device_register()`.

## Risks

The wait path switches between interrupt-driven waits for most operations and polling for reads; GPIO errors or missed interrupts become I/O failures. DMA is used only for aligned, DMA-addressable, sufficiently large transfers and must fall back to PIO for panic writes. Timing optimization depends on version-derived frequency and valid GPMC chip-select data. Shutdown intentionally zeroes BufferRAM, so it must only run after MTD use is stopped.

## Test/Build Signals

Build signals include successful compilation with OMAP GPMC, GPIO, DMAengine, and OneNAND support. Runtime signals include probe logs showing CS, physical/virtual base, and DMA or PIO mode; successful `onenand_scan()` ID output; optional "optimized timings" logs; MTD partition registration; read/write operations that use DMA without timeout logs; and clean remove/shutdown behavior.
