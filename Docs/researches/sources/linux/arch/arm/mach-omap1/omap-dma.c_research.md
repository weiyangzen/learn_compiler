# Research: sources/linux/arch/arm/mach-omap1/omap-dma.c

## Purpose
Runtime OMAP DMA engine implementation for OMAP1 and later families, with OMAP1-specific behavior behind platform data. It provides the legacy OMAP DMA API, channel allocation, channel programming, interrupt handling, and the platform driver that binds to the system-DMA device set up in `dma.c`.

## Important APIs/Data Structures
- Legacy exported APIs such as `omap_request_dma()`, `omap_free_dma()`, `omap_start_dma()`, `omap_stop_dma()`, `omap_set_dma_*()`, and position/status queries.
- Global platform hooks `p` and `d`, populated from `omap_system_dma_plat_info` and `omap_dma_dev_attr` during probe.
- `dma_chan[]`: logical channel state array protected by `dma_chan_lock`.
- `omap_system_dma_driver`: platform driver bound by `omap_system_dma_probe()`.

## Control Flow
- Probe reads platform data from the system-DMA device, allocates channel state, requests IRQs, and initializes hardware through the OMAP-family-specific callbacks.
- Legacy API calls program channel registers through the abstracted `p->dma_read/write()` methods supplied by `dma.c`.
- Interrupt handling walks DMA channels and dispatches registered callbacks for block/drop/timeout conditions.

## Dependencies
- Depends on the companion platform data and resources published by `dma.c`.
- Uses OMAP1 I/O helpers, SoC-family checks, and the generic Linux platform-driver/IRQ APIs.

## Integration Points
- MCBSP, MMC, framebuffer, USB device, and any legacy DMA consumer on OMAP1 ultimately route through these exported APIs or the DMA-engine facade.
- `omap_get_plat_info()` exposes the platform-data view for other kernel consumers.

## Risks
- The file carries both legacy OMAP DMA API support and DMA-engine platform-driver logic, which increases coupling and state complexity.
- Many exported functions assume the probe completed successfully and that channel numbering/capability metadata match the underlying SoC.
- Burst-mode and 1510/16xx compatibility differences are enforced with hard failures (`BUG()` in some paths), so invalid callers can crash the system.

## Test/Build Signals
- Build signals include successful export of the legacy DMA symbols and `arch_initcall` driver registration.
- Runtime signals are successful probe, IRQ request, channel allocation, and correct DMA-backed transfers for registered peripherals.
