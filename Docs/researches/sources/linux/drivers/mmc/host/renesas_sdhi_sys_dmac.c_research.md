# Research: sources/linux/drivers/mmc/host/renesas_sdhi_sys_dmac.c

## Purpose
`renesas_sdhi_sys_dmac.c` is the Renesas SDHI platform front end for controllers using external/system DMAengine channels. It provides compatible-specific SDHI configuration for older SH-Mobile, RZ, R-Car Gen1, and R-Car Gen2 controllers, implements TMIO DMA callbacks using DMAengine RX/TX channels, and delegates common host initialization to `renesas_sdhi_probe()`.

## Important APIs and Data Structures
The file defines `renesas_sdhi_of_data` instances for default, RZ, R-Car Gen1, and R-Car Gen2 hardware. Gen2 data includes SCC tap definitions, 32-bit data port flags, DMA bus width, RX data-port offset, SCC offset, CMD23 capability, and large block-count support. `renesas_sdhi_sys_dmac_dma_ops` implements `.start`, `.enable`, `.request`, `.release`, `.abort`, and `.dataend` for TMIO. DMA state is shared through `struct renesas_sdhi_dma`, especially `dma_dataend` completion and the core `enable` callback.

## Control Flow
`renesas_sdhi_sys_dmac_probe()` passes the matched OF data and SYS DMAC ops into `renesas_sdhi_probe()`. `request_dma()` obtains TX and RX DMA channels either from legacy platform channel data or device-tree channel names, configures slave addresses/widths, allocates a one-page bounce buffer, initializes completion and issue work, and enables SDHI DMA. `start_dma()` selects RX or TX, validates 2-byte alignment and length, optionally uses the bounce buffer for a single unaligned SG entry, maps the SG, prepares a DMA descriptor, registers `renesas_sdhi_sys_dmac_dma_callback()`, submits it, and marks DMA on. `issue_work_fn()` enables DATAEND IRQs and issues the pending DMA channel. The DMA callback unmaps, waits for the controller data-end completion, and then calls `tmio_mmc_do_data_irq()`.

## Dependencies
The driver depends on DMAengine, DMA mapping, scatterlists, local page mapping for TX bounce copying, TMIO MMC internals, the Renesas SDHI core/header, OF match data, PM runtime, and legacy SH-DMA filter support through `shdma_chan_filter`. It assumes both TX and RX DMA are available together; otherwise it avoids DMA or falls back to PIO.

## Integration Points
The platform driver is named `sh_mobile_sdhi` and matches SH-Mobile, RZ, R-Car Gen1/Gen2, and generic `renesas,sdhi-shmobile` compatibles. It integrates with the core through `renesas_sdhi_probe()` and with TMIO via `tmio_mmc_dma_ops`. The core-level `renesas_sdhi_enable_dma()` toggles SDHI DMA registers and SDBUF width, while this file owns external DMA channel lifecycle and bounce buffer management.

## Risks
DMA fallback releases both channels after a descriptor/setup failure, so later transfers remain PIO. The alignment rules allow a bounce buffer only for a single unaligned SG entry fitting in one page. TX bounce copying relies on `kmap_local_page()` and correct offset/length handling. Completion waits for both DMA callback and controller data-end; if DATAEND is lost the callback can block. The minimum DMA length avoids very small transfers, and channel configuration must match data-port offset and bus width for each compatible.

## Test and Build Signals
Build coverage should include Renesas SDHI core, TMIO MMC, DMAengine, SH-DMA compatibility, OF, and runtime PM. Probe should acquire both DMA channels and allocate the bounce buffer, or operate in non-DMA mode without crashing. Runtime validation should cover aligned and unaligned single-SG transfers, multi-SG alignment rejection, short-transfer PIO path, RX and TX DMA, abort termination, DATAEND/DMA completion ordering, DMA fallback warnings, Gen2 SCC tuning through shared core, and runtime suspend/resume.
