# Research: sources/linux/sound/soc/atmel/atmel-i2s.c

## Purpose
This is the Atmel SAMA5D2 I2S controller ASoC CPU DAI driver. It exposes playback and capture DAIs, configures I2S master/slave mode, sample format, mono mode, master-clock generation, DMA addresses, and error interrupts.

## Important APIs and Data Structures
Important register macros define I2SC control, mode, status, interrupt, RHR/THR, and version registers. `struct atmel_i2s_gck_param` maps sample rates to generated master-clock settings. `struct atmel_i2s_dev` stores device state, regmap, clocks, DMA data, DAI format, selected clock parameter, capabilities, and clock-use count.

## Control Flow
Probe maps MMIO, initializes regmap, requests IRQ, gets `pclk` and optional `gclk`, initializes clock muxing, enables `pclk`, logs version, enables underrun/overrun interrupts, registers the component/DAI, sets DMA addresses, and registers DMAEngine PCM. `set_fmt` stores DAI format. `hw_params` validates I2S format, master/slave mode, mono/stereo, and sample width, then updates `MR`. Trigger enables/disables TX/RX and starts/stops the master clock generator when needed.

## Dependencies
The driver depends on OF, clocks, regmap MMIO, platform IRQ/MMIO APIs, ASoC DAI/component APIs, and DMAEngine PCM.

## Integration Points
It binds `atmel,sama5d2-i2s` and is typically connected by DT-based machine drivers or audio graph cards. DMAEngine uses `THR` for playback and `RHR` for capture.

## Risks
The snapshot contains an apparent duplicated `if (sr & ATMEL_I2SC_SR_RXRDY)` block in `atmel_i2s_prepare()`, a compile/syntax risk depending on exact file state. Master mode requires a valid `gclk`; without it only slave mode can work. Only I2S bus format is accepted despite register definitions for other formats.

## Test and Build Signals
Build signals are clean compilation with DMAEngine PCM and regmap. Runtime signals include version logging, successful DAI/PCM registration, error interrupt logging for underrun/overrun, working master-clock transitions, and playback/capture DMA through configured FIFOs.
