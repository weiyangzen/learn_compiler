# Research: sources/linux/sound/soc/atmel/atmel-pdmic.c

## Purpose
This is the Atmel SAMA5D2 PDMIC ASoC driver. It provides a capture-only CPU DAI, DMAEngine PCM backend, microphone gain/filter controls, overrun interrupt handling, and a self-contained dummy-codec sound card.

## Important APIs and Data Structures
`struct atmel_pdmic_pdata` stores DT microphone frequency limits, offset, and card name. `struct atmel_pdmic` stores MMIO/regmap, clocks, IRQ, active substream, and pdata. Important objects include `atmel_pdmic_cpu_dai`, `atmel_pdmic_cpu_dai_component`, `atmel_pdmic_dmaengine_pcm_config`, `mic_gain_table`, and `atmel_pdmic_regmap_config`.

## Control Flow
Probe parses DT, validates mic frequency bounds and offset, configures `gclk` to one third of `pclk`, maps registers, requests the overrun IRQ, derives supported sample-rate bounds, registers the component/DAI, registers DMAEngine PCM, builds a one-link card, and registers it. Startup enables clocks, clears control, stores the substream, and enables overrun interrupts. `hw_params` validates mono capture and 16/32-bit samples, selects OSR, chooses PCK or GCK prescaler, and programs mode/DSP registers. Trigger enables or disables PDM capture.

## Dependencies
It depends on OF, clocks, platform IRQ/MMIO, regmap MMIO, ASoC, DMAEngine PCM, TLV controls, and register macros from `atmel-pdmic.h`.

## Integration Points
It binds `atmel,sama5d2-pdmic`, uses DMA reads from `PDMIC_CDR`, and exposes controls for mic gain, high-pass filter bypass, and SINCC filter bypass.

## Risks
Only one capture channel is supported. Rate bounds are derived from mic DT values and current clocks, so invalid DT clock/frequency data can reject normal captures. The IRQ handler calls `snd_pcm_stop_xrun(dd->substream)` and assumes a valid active substream after startup.

## Test and Build Signals
Build signals are clean compilation with `REGMAP_MMIO` and DMAEngine PCM. Runtime signals include valid rate_min/rate_max publication, successful mono capture, functional gain/filter controls, and xrun stop on `PDMIC_ISR_OVRE`.
