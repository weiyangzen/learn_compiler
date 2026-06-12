# Research: sources/linux/drivers/mmc/host/renesas_sdhi_internal_dmac.c

## Purpose
`renesas_sdhi_internal_dmac.c` is the Renesas SDHI platform front end for controllers with an internal DMAC. It supplies compatible-specific OF data and SoC quirks, implements internal DMAC register programming and completion synchronization, installs DMA pre/post request hooks, and delegates shared host setup to `renesas_sdhi_probe()`.

## Important APIs and Data Structures
The file defines internal DMAC register offsets (`DM_CM_DTRAN_*`, `DM_CM_INFO*`, `DM_DTRAN_ADDR`) and bit fields for channel selection, address mode, reset, transfer end, and errors. It defines many `renesas_sdhi_of_data` and `renesas_sdhi_quirks` instances for R-Car Gen3/Gen4, RZ/A2, and RZ/G2L-style compatibles. `enum renesas_sdhi_dma_cookie` tracks unmapped, pre-mapped, and actively mapped scatterlists. `renesas_sdhi_internal_dmac_dma_ops` implements TMIO DMA callbacks including start, enable, request, release, abort, dataend, end, and DMA IRQ.

## Control Flow
`renesas_sdhi_internal_dmac_probe()` obtains OF data/quirks, overrides quirks from `soc_device_match()` when needed, sets a large DMA segment size, and calls `renesas_sdhi_probe()`. During request setup, `renesas_sdhi_internal_dmac_request_dma()` initializes DMAC IRQ masks, marks synthetic RX/TX channels as enabled, initializes work items, and installs MMC pre/post request hooks. `start_dma()` maps the request, validates 128-byte alignment, handles fixed/incrementing address mode and RX-sharing quirks, enables DMA, writes mode/address registers, and marks `host->dma_on`. Controller data-end and DMAC IRQ set separate bits; only when both have arrived does work call `tmio_mmc_do_data_irq()`.

## Dependencies
The driver depends on the Renesas SDHI core/header, TMIO MMC internals, DMA mapping APIs, scatterlists, SoC matching, OF match data, and internal DMAC MMIO registers that are part of the SDHI block. It does not request standard DMAengine channels; instead it uses dummy non-null channel pointers as enable flags for TMIO.

## Integration Points
The platform driver is named `renesas_sdhi_internal_dmac` and registers many `renesas,sdhi-*` compatibles. It integrates with the SDHI core through `renesas_sdhi_probe()` and with TMIO via `tmio_mmc_dma_ops`. It also extends `host->ops.pre_req` and `host->ops.post_req` for early DMA mapping. Quirk integration spans OF match data and SoC revision matching, including HS400 disabling, 4-tap mode, bad taps, calibration tables, fixed address mode, old INFO1 layout, and one-RX-channel enforcement.

## Risks
The internal DMAC requires 128-byte-aligned buffers; unaligned requests fall back to PIO. Some SoCs allow only one RX DMAC user globally, enforced by a global bit, so concurrency across controllers is intentionally constrained. Completion requires both DMA end and SD access end; missing either can stall completion. Dummy channel pointers are a TMIO contract and can be fragile. Old INFO1 bit layout and fixed-address mode quirks must match SoC revision exactly. Pre-mapped request cookies require careful unmap rules.

## Test and Build Signals
Build coverage should include Renesas SDHI core, TMIO MMC, OF, SoC matching, and internal DMAC driver config. Probe should match the correct compatible and revision quirks and set max segment size. Runtime validation should cover aligned DMA reads/writes, unaligned PIO fallback, pre_req/post_req unmapping, DMA abort/reset, concurrent RX requests on affected SoCs, old INFO1 layout devices, fixed-address-mode devices, HS400 tuning/calibration paths, runtime PM, and system suspend/resume through shared SDHI hooks.
