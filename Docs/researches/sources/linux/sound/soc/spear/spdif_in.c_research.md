# Research: sources/linux/sound/soc/spear/spdif_in.c

## Purpose
This file implements the SPEAr SPDIF input ASoC DAI for capture streams.

## Important APIs/Data Structures
`struct spdif_in_dev` stores clock, SPEAr DMA data, saved format, MMIO base, reset callback, IRQ, DMAengine capture metadata, and PCM config. The DAI supports stereo capture at 32 kHz through 192 kHz in S16_LE or IEC958 subframe format.

## Control Flow
Probe maps registers, gets FIFO IO resource and IRQ, obtains clock and platform data, fills DMA parameters, requests IRQ, registers the component/DAI, and registers SPEAr DMAengine PCM. DAI probe assigns capture DMA data. `hw_params` stores requested format. Trigger enables clock, configures control/IRQ bits, applies format, and starts capture; stop clears sample/enable bits, masks IRQs, optionally resets the peripheral, and disables the clock. IRQ handler reports FIFO and range errors.

## Dependencies
It depends on platform data `spear_spdif_platform_data`, SPEAr DMA metadata, clocks, MMIO, IRQs, ASoC, and the local PCM helper.

## Integration Points
The platform driver name is `spdif-in`, with module alias `platform:spdif_in`. It uses `devm_spear_pcm_platform_register` and the platform-provided DMA filter.

## Risks
The driver requires platform data and a separate IORESOURCE_IO FIFO resource. It is not DT-native. IRQ handler only logs errors and clears status.

## Test/Build Signals
Build with `CONFIG_SND_SPEAR_SPDIF_IN` plus PCM helper. Runtime tests should validate platform-data probe, capture in both formats, IRQ error handling, and clock enable/disable balance.
