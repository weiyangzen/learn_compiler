# Research: sources/linux/sound/soc/atmel/mchp-pdmc.c

## Purpose
This file implements the Microchip Pulse Density Microphone Controller capture DAI. It configures PDM microphone mapping, oversampling/filter settings, capture-only DMA, ALSA controls for audio filtering/SINC order, and a custom channel-map control that reflects physical microphone placement.

## Important APIs and Data Structures
- `struct mchp_pdmc` stores microphone DS/edge mapping, clocks, regmap, DMA data, enabled channel mask, saved suspend IRQ mask, startup delay, microphone count, SINC order, audio-filter state, and busy-stream state.
- `struct mic_map` maps a logical ALSA channel to a PDM data line position and clock edge.
- `struct mchp_pdmc_chmap` backs the PCM channel-map control and links ALSA controls to the PCM and driver state.
- `mchp_pdmc_dai_ops` provides format validation, startup reset/constraints, `hw_params()`, trigger handling, DAI probe, and `pcm_new()` channel-map control creation.

## Control Flow
Probe reads `microchip,mic-pos`, validates unique DS/edge pairs, gets `pclk` and `gclk`, maps registers, initializes regmap and IRQ, sets default audio filter and SINC order, enables runtime PM, registers DMAengine PCM with a process hook, and registers the capture DAI. Startup resets the hardware and constrains ALSA channel count to the number of microphones. `hw_params()` validates requested channels, computes the best oversampling ratio by rounding `gclk`, sets the clock rate, writes MR/CFGR, configures DMA burst size, and marks the stream busy. Trigger start enables requested microphones, waits for microphone startup, drains stale FIFO samples, clears interrupts, and enables error IRQs. Stop/suspend disables IRQs and channel enables.

## Dependencies
The driver depends on ASoC, DMAengine PCM, regmap, runtime PM, device tree properties, common clocks, and Microchip PDMC DT binding constants for clock edges. It uses ALSA control APIs for custom mixer and channel-map controls.

## Integration Points
The compatible string is `microchip,sama7g5-pdmc`. Machine drivers bind to the `mchp-pdmc` CPU DAI as capture-only PDM. The `microchip,mic-pos` and optional `microchip,startup-delay-us` properties directly shape channel mapping and startup timing. DMAengine reads from `MCHP_PDMC_RHR`, with `mchp_pdmc_process()` clearing the channel index bits in captured samples.

## Risks
The channel-map controls write hardware configuration from get/put paths, so control access can affect active mapping. Audio filter and SINC order changes are blocked only once `busy_stream` is set in `hw_params()`. Clock rate selection is best-effort and may silently choose a rounded rate. Startup delay and FIFO-clearing assumptions are hardware sensitive and may affect pop/noise behavior.

## Test and Build Signals
Useful build signals are successful compilation with PDMC binding headers and runtime PM enabled. Runtime validation should cover probe with valid/invalid `microchip,mic-pos`, capture at supported channel counts and rates, ALSA control changes before and during capture, channel-map TLV visibility, and overrun/underrun warnings from the IRQ handler.
