# Research: sources/linux/sound/soc/renesas/rz-ssi.c

## Purpose
This file implements the Renesas RZ/G2L SSIF-2 ASoC CPU DAI and PCM component driver. It exposes one stereo playback/capture DAI named `rz-ssi-dai`, supports I2S format at 8 kHz through 48 kHz, and drives the SSI block through either DMA or PIO FIFO interrupts.

## Important APIs/data structures
`struct rz_ssi_priv` is the device-wide state: MMIO base, clocks, reset, IRQ numbers, playback/capture stream state, polarity flags, DMA mode, and cached full-duplex hardware parameters. `struct rz_ssi_stream` tracks one PCM direction, including substream, buffer positions, DMA channel, underrun/overrun counters, and the selected transfer callback. The ASoC surfaces are `rz_ssi_dai_ops`, `rz_ssi_pcm_hardware`, `rz_ssi_soc_dai`, and `rz_ssi_soc_component`. Register helpers wrap `readl`, `writel`, and masked updates for `SSICR`, `SSISR`, `SSIFCR`, `SSIFSR`, FIFO data registers, and clock/FIFO control registers.

## Control flow
Probe maps resources, gets `ssi`, `ssi_sfr`, `audio_clk1`, and `audio_clk2`, requests DMA channels or falls back to PIO, installs error and FIFO interrupts, gets reset control, enables runtime PM, and registers the component/DAI. `hw_params` validates stereo and 16/24/32-bit samples, caches parameters, software-resets the block, and programs clock source/divider and word lengths. `trigger` initializes stream state, configures DMA when available, queues initial DMA periods or PIO FIFO data, and starts TX/RX. Interrupt handling services error/idle, TX empty, RX full, and shared RT interrupts, restarting the SSI after recoverable FIFO underrun/overrun. DMA completion advances ALSA period accounting and queues the next period.

## Dependencies
The driver depends on Linux platform-device, clk, reset, DMAEngine, IRQ, runtime PM, and ASoC PCM/DAI APIs. Device tree must provide compatible `renesas,rz-ssi`, register resources, named clocks, reset, and named IRQs. DMA integration expects `tx`/`rx` channels or a shared `rt` channel; otherwise PIO IRQs named `dma_tx`, `dma_rx`, or `dma_rt` are required.

## Integration points
It registers as platform driver `rz-ssi-pcm-audio` and component `rz-ssi`. Machine drivers connect to `rz-ssi-dai`; PCM buffers are allocated with managed device DMA buffers. Runtime PM asserts/deasserts reset, while system sleep uses runtime PM force suspend/resume. The DAI format path requires the CPU to provide bit/frame clocks and only accepts I2S.

## Risks
Full duplex requires both directions to use identical cached hardware parameters and has careful `dup` state sequencing; mismatched stream starts can expose clock/FIFO reset ordering bugs. DMA fallback can occur after slave configuration failure, changing transfer mode at trigger time. PIO mode directly copies FIFO samples into `runtime->dma_area` and relies on period/buffer pointer accounting being exact. Error recovery stops, refills/refetches, and restarts streams, so repeated FIFO errors may produce audible gaps while reporting only counters on shutdown.

## Test/build signals
Build coverage comes from compiling this file with ASoC, DMAEngine, PM runtime, and Renesas platform support. Useful runtime signals are successful component registration, `DMA enabled` versus `DMA not available, using PIO`, lack of `Rate not divisible by audio clock source`, and stable playback/capture period callbacks without underrun/overrun logs.
