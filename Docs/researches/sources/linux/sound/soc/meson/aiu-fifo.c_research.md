# Research: sources/linux/sound/soc/meson/aiu-fifo.c

## Purpose
This file provides the shared AIU playback FIFO implementation used by AIU I2S and SPDIF FIFO DAIs. It handles DMA buffer setup, FIFO start/stop, pointer reporting, IRQ period notification, startup/shutdown constraints, and per-DAI FIFO private allocation.

## Important APIs and Data Structures
The central data structure is `struct aiu_fifo` from `aiu-fifo.h`, stored as playback DMA data on each FIFO DAI. Exported helper functions include `aiu_fifo_pointer()`, `aiu_fifo_trigger()`, `aiu_fifo_prepare()`, `aiu_fifo_hw_params()`, `aiu_fifo_startup()`, `aiu_fifo_shutdown()`, `aiu_fifo_pcm_new()`, `aiu_fifo_dai_probe()`, and `aiu_fifo_dai_remove()`.

Local register offsets are relative to each FIFO's `mem_offset`, allowing the same helper to serve I2S and IEC958 memory windows.

## Control Flow
DAI probe allocates `struct aiu_fifo` and stores it in playback DMA data. Startup applies the FIFO-specific `snd_pcm_hardware`, constrains buffer and period byte steps to the FIFO block size, enables the FIFO peripheral clock, and requests the FIFO IRQ. `hw_params` writes DMA start/current/end addresses and channel masks for full memory reads. Prepare toggles the FIFO init bit. Trigger enables or disables fill/empty FIFO operation. The IRQ handler calls `snd_pcm_period_elapsed()`. Shutdown frees the IRQ and disables the pclk. `pcm_new` coerces a 32-bit DMA mask and allocates a managed DMA buffer.

## Dependencies
The file depends on ASoC component/DAI APIs, ALSA PCM runtime helpers, DMA mapping APIs, Linux clock APIs, and the per-DAI fields supplied through `aiu-fifo.h`.

## Integration Points
`aiu-fifo-i2s.c` and `aiu-fifo-spdif.c` call these helpers from their DAI ops. `aiu.c` uses `aiu_fifo_pointer()` as the AIU CPU component pointer callback. Machine drivers see the result as normal ALSA playback PCMs backed by AIU FIFO hardware.

## Risks
Pointer calculation subtracts a 32-bit cast of `runtime->dma_addr`; platforms must stay within the supported 32-bit DMA address range enforced in `pcm_new`. The IRQ handler assumes every FIFO IRQ means a period elapsed and does not inspect hardware status. Startup request/clock ordering must be mirrored by shutdown to avoid stale IRQs or inaccessible registers.

## Test and Build Signals
Build signals include successful AIU composite module linkage with both FIFO users. Runtime signals include DMA buffer allocation, period and buffer size constraints, valid pointer movement during playback, period elapsed notifications from FIFO IRQs, and no IRQ or clock leaks after stream shutdown.
