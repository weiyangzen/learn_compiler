# Research: sources/linux/sound/soc/atmel/atmel-classd.c

## Purpose
This is the Atmel SAMA5D2 CLASSD ASoC driver. It registers a playback-only CPU DAI, DMAEngine PCM backend, ALSA controls for amplifier DSP/mixer settings, and a simple internal sound card using the dummy codec.

## Important APIs and Data Structures
`struct atmel_classd_pdata` stores DT-derived PWM, non-overlap, and card-name settings. `struct atmel_classd` holds MMIO/regmap, clocks, IRQ, physical FIFO base, and pdata. Key objects are `atmel_classd_cpu_dai`, `atmel_classd_cpu_dai_component`, `atmel_classd_dmaengine_pcm_config`, `sample_rates[]`, and the regmap defaults.

## Control Flow
Probe reads DT/platform data, gets IRQ and `pclk`/`gclk`, maps registers, creates a regmap, registers the component/DAI, registers DMAEngine PCM, builds a one-link card, and registers it. Startup enables clocks and clears `CLASSD_THR`. `hw_params` chooses the closest supported sample-rate entry, sets `gclk`, and programs DSP clock/frame fields. Trigger enables or disables left/right output; mute updates mute bits.

## Dependencies
It depends on OF, clocks, platform MMIO, regmap MMIO, ASoC, DMAEngine PCM, and register definitions in `atmel-classd.h`.

## Integration Points
The driver binds `atmel,sama5d2-classd`, exposes a self-contained `CLASSD` card, and uses DMA writes to `CLASSD_THR`. It integrates with ALSA controls for volume, deemphasis, mono, swap, and EQ.

## Risks
The snapshot shows a duplicated `case 20:` in non-overlap setup. The driver chooses the closest sample rate from a table rather than rejecting unsupported rates, so requested and programmed rates may differ. Only 16-bit playback is supported by the DMA config.

## Test and Build Signals
Build signals are clean compilation with `REGMAP_MMIO` and DMAEngine PCM. Runtime signals include successful `atmel,sama5d2-classd` probe, card registration, working S16_LE playback over DMA, correct clock-rate changes, and functional ALSA controls.
