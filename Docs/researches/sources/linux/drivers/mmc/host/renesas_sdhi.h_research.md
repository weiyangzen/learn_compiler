# Research: sources/linux/drivers/mmc/host/renesas_sdhi.h

## Purpose
`renesas_sdhi.h` is the shared private interface for the Renesas SDHI driver family. It defines common configuration, quirk, DMA, and private host state used by the SDHI core and the SYS DMAC/internal DMAC front-end drivers, and declares the core probe/remove/suspend/resume entry points.

## Important APIs and Data Structures
`struct renesas_sdhi_scc` stores SCC tuning tap values. `struct renesas_sdhi_of_data` describes per-compatible TMIO flags, OCR mask, capabilities, DMA bus width and offsets, bus shift, SCC offset/taps, maximum block/segment limits, and SDHI flags. `struct renesas_sdhi_quirks` captures HS400, fixed-address DMA, RX-DMA sharing, INFO1 layout, manual tap correction, bad taps, and calibration-table behavior. `struct renesas_sdhi_dma` stores DMA end flags, bus width/filter callbacks, an enable callback, data-end completion, and completion work. `struct renesas_sdhi` is the private state containing clocks, TMIO platform data, DMA private state, quirks, pinctrl states, SCC/tuning state, reset, TMIO host, and optional regulator device.

## Control Flow
The header has no executable control flow. It establishes the types used by `renesas_sdhi_probe()` to populate a TMIO host, by DMA front ends to advertise `tmio_mmc_dma_ops`, and by the core to access private state through `host_to_priv(host)`.

## Dependencies
It depends on Linux device, DMAengine, platform-device, workqueue headers, and the local `tmio_mmc.h` interface. The exported functions are implemented in `renesas_sdhi_core.c`; the DMA-specific drivers include this header to pass configuration and quirk data into the shared core.

## Integration Points
The main integration points are `renesas_sdhi_probe()`, `renesas_sdhi_remove()`, `renesas_sdhi_suspend()`, and `renesas_sdhi_resume()`. The `host_to_priv()` macro ties a `tmio_mmc_host` back to `struct renesas_sdhi` by assuming `host->pdata` points at the embedded `mmc_data`. DMA front ends share `SDHI_DMA_END_FLAG_DMA` and `SDHI_DMA_END_FLAG_ACCESS` to synchronize controller data-end and DMA completion.

## Risks
The structures encode cross-file contracts: changing field meaning or initialization order can break both DMA front ends and the core. `host_to_priv()` depends on stable embedding of `tmio_mmc_data` inside `struct renesas_sdhi`. Quirk booleans can combine in SoC-specific ways, so broad changes risk HS400 tuning or DMA regressions on only some Renesas variants.

## Test and Build Signals
Build signals include successful compilation of `renesas_sdhi_core.c`, `renesas_sdhi_internal_dmac.c`, and `renesas_sdhi_sys_dmac.c` against the same declarations. Runtime signals are indirect: core probe receives expected OF data/quirks, DMA front ends can access shared completion/work state, suspend/resume link correctly, and HS400/SCC tuning state remains coherent across core and DMA-specific code.
