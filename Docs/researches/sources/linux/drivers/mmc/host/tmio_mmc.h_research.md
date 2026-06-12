# Research: sources/linux/drivers/mmc/host/tmio_mmc.h

## Purpose

`tmio_mmc.h` is the shared private header for the TMIO/MMC core and TMIO-derived platform drivers. It defines register offsets, status and interrupt bit masks, DMA hooks, the shared `tmio_mmc_host` state object, exported core entry points, and register access helpers for 16-, 32-, and optional 64-bit data ports.

## Important APIs and Data Structures

- Register definitions cover command, argument, response, merged status/IRQ-mask pairs, clock, transfer length, card options, data port, SDIO status/mask, DMA enable, reset, version, SDIF mode, and SoC-specific status registers.
- `TMIO_STAT_*`, `TMIO_MASK_*`, `TMIO_SDIO_*`, `CARD_OPT_*`, and `CLK_CTL_*` define the common status, interrupt, SDIO, bus-width, and clock semantics used by the core.
- `struct tmio_mmc_dma_ops` is the platform DMA contract: start, enable, request, release, abort, dataend, and optional end/dma_irq hooks.
- `struct tmio_mmc_host` stores active command/request/data state, PIO scatterlist cursor, DMA channels and work, timeout work, IRQ mask caches, locks, platform callbacks, and platform data.
- Exported declarations include host allocation/probe/remove, IRQ handling, data-end signaling, IRQ mask helpers, and runtime PM helpers.
- Inline accessors abstract bus shift and mixed-width register access.

## Control Flow

This header has no executable probe path by itself. It provides the structures and helpers used by `tmio_mmc_core.c` and glue drivers. A platform driver fills `struct tmio_mmc_data`, calls `tmio_mmc_host_alloc()`, sets mandatory `clk_enable` and `set_clock` callbacks plus optional hooks, requests an IRQ using `tmio_mmc_irq()`, and then calls `tmio_mmc_host_probe()`. During requests, the core updates fields in `tmio_mmc_host` and invokes `tmio_mmc_dma_ops` when DMA is available.

Register access helpers are part of the control-flow contract: normal registers are shifted by `host->bus_shift`, merged 32-bit status/mask writes are emitted as two 16-bit writes, and writes to status/mask include `host->sdcard_irq_setbit_mask` where required by some hardware.

## Dependencies

- Linux DMAengine, highmem, MMIO, mutex, pagemap, scatterlist, spinlock, interrupt, and workqueue headers.
- MMC core types are used through declarations and host fields.
- `linux/platform_data/tmio.h` users supply platform flags and capabilities consumed by the core.

## Integration Points

- Included by the TMIO core and TMIO-family platform drivers such as UniPhier and Renesas SDHI variants.
- `tmio_mmc_irq()` is intended as the shared IRQ handler registered by glue drivers.
- `tmio_mmc_do_data_irq()` lets DMA backends report transfer completion into the core.
- Platform glue can override MMC host ops through `host->ops` after allocation and before registration.

## Risks

- Status and mask registers are merged by the driver although the hardware exposes adjacent 16-bit registers; access helper changes can break IRQ acknowledge/masking.
- `bus_shift` must match the glue driver's register spacing; wrong values redirect every MMIO access.
- Optional callbacks are invoked from different contexts, including IRQ, workqueue, runtime PM, and `set_ios()` paths; callback implementers must respect those contexts.
- `write16_hook` can suppress register writes, so core code may not have the side effects it appears to have.
- The 64-bit data-port helpers are only compiled on `CONFIG_64BIT`, making data path behavior configuration dependent.

## Test and Build Signals

- Build coverage comes from compiling `tmio_mmc_core.c` and at least one platform glue driver that includes this header.
- Static checks should verify field usage under `host->lock`, callback nullability, `bus_shift` assumptions, and DMA op coverage.
- Runtime validation is indirect: TMIO platform drivers should exercise command, PIO, DMA, SDIO IRQ, card detect, reset, runtime PM, and register-width variants.

