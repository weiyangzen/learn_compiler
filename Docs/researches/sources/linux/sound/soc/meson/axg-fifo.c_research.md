# Research: sources/linux/sound/soc/meson/axg-fifo.c

## Purpose
This file implements the shared PCM/platform operations for AXG/G12A FIFO front ends. It handles DMA buffer setup, FIFO IRQs, trigger enable, pointer reporting, runtime constraints, reset/clock management, regmap setup, and component registration for playback and capture FIFO variants.

## Important APIs and Data Structures
`struct axg_fifo` and `struct axg_fifo_match_data` are declared in `axg-fifo.h` and consumed here. `axg_fifo_hw` describes common PCM capabilities: interleaved mmap, block transfer, pause, optional no-period-wakeup, up to 128 channels, and 1 MiB max buffer.

Exported APIs include `axg_fifo_pcm_open()`, `axg_fifo_pcm_close()`, `axg_fifo_pcm_hw_params()`, `g12a_fifo_pcm_hw_params()`, `axg_fifo_pcm_hw_free()`, `axg_fifo_pcm_pointer()`, `axg_fifo_pcm_trigger()`, `axg_fifo_pcm_new()`, and `axg_fifo_probe()`.

## Control Flow
`axg_fifo_probe()` reads match data, maps registers, initializes regmap, obtains pclk, reset, IRQ, threshold regmap field, reads `amlogic,fifo-depth` or defaults to 256 bytes, and registers the matched component/DAI.

PCM open sets hardware constraints, requests a threaded IRQ, enables pclk, selects DDR-read pointer reporting in `FIFO_STATUS2`, disables DMA and IRQs, clears pending interrupts, and deasserts the memory arbiter reset. `hw_params` writes DMA start/end, period interrupt burst count, threshold, and IRQ enable depending on `no_period_wakeup`; the G12A variant also writes `FIFO_INIT_ADDR`. Trigger toggles DMA enable. The IRQ handler acknowledges status and calls `snd_pcm_period_elapsed()` for repeat-count interrupts. Close asserts reset, disables pclk, and frees the IRQ.

## Dependencies
The file depends on regmap MMIO, regmap fields, clocks, resets, OF IRQ/resource helpers, ASoC component/DAI/PCM APIs, and `axg-fifo.h`.

## Integration Points
FRDDR and TODDR variant drivers supply `axg_fifo_match_data` and call `axg_fifo_probe()` from their platform driver probe. Component callbacks in those drivers point back to the exported PCM operations in this file.

## Risks
The IRQ is requested before pclk is enabled; error unwinding must keep this order mirrored. Missing `amlogic,fifo-depth` falls back to 256 bytes for old DTs, which may be conservative but affects threshold behavior. Pointer reporting subtracts a 32-bit DMA address value from the hardware pointer; DMA address range assumptions matter. `request_threaded_irq()` is used for non-atomic links and period elapsed is only generated for `FIFO_INT_COUNT_REPEAT`.

## Test and Build Signals
Build signals include shared AXG FIFO module compilation and successful linkage from FRDDR/TODDR modules. Runtime signals include probe with pclk/reset/IRQ/depth, open/close reset sequencing, correct period interrupts unless no-period-wakeup is requested, valid DMA pointer movement, and no unexpected IRQ storms in debug logs.
