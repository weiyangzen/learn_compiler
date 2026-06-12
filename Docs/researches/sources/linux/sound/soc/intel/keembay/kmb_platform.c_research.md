# Research: sources/linux/sound/soc/intel/keembay/kmb_platform.c

## Purpose

This file implements the Intel KeemBay ASoC CPU DAI/platform driver for I2S, HDMI-over-I2S, and TDM audio paths, supporting either programmed I/O or dmaengine-backed transfers.

## Important APIs and Data Structures

- `kmb_pcm_hardware` defines PIO PCM constraints, formats, rates, periods, and buffer sizing.
- `struct kmb_i2s_info` from the companion header holds MMIO bases, clocks, DMA data, stream pointers, FIFO threshold, mode flags, and clock configuration.
- DAI ops include `kmb_dai_startup()`, `kmb_dai_hw_params()`, `kmb_dai_prepare()`, `kmb_dai_trigger()`, `kmb_dai_hw_free()`, and `kmb_set_dai_fmt()`.
- Component drivers differ for PIO (`kmb_component`) and DMA (`kmb_component_dma`).

## Control Flow

Probe maps I2S and PSS registers, enables APB clock, reads FIFO depth, detects PIO by absence of `dmas`, registers IRQ/component or dmaengine/component, and disables all channels. Runtime format setup programs channel count, data width, PSS mode, FIFO thresholds, CCR, and optional I2S clock rate. Triggers enable I2S, stream engines, IRQs or DMA handshakes; stop/free clears interrupts and disables engines. In PIO mode the IRQ handler transfers samples between DMA area and split left/right FIFOs and reports period elapsed.

## Dependencies

The driver depends on OF compatibles `intel,keembay-i2s`, `intel,keembay-hdmi-i2s`, and `intel,keembay-tdm`, `apb_clk`, `osc`, MMIO resources, optional DMA channels, optional IRQs, and ASoC/dmaengine APIs.

## Integration Points

It registers CPU DAIs named `intel_kmb_i2s`, `intel_kmb_hdmi_i2s`, and `intel_kmb_tdm` for machine drivers. DMA users receive `snd_dmaengine_dai_dma_data`; PIO users receive custom component PCM callbacks.

## Risks

Master clock mode only supports two channels, while multichannel TDM rejects clock-provider mode. PIO pointer updates use `cmpxchg()` but still depend on IRQ cadence and FIFO thresholds. HDMI IEC958 data is rewritten in-place. Missing `dmas` changes the entire transfer path.

## Test and Build Signals

Build with `CONFIG_SND_SOC_INTEL_KEEMBAY` should produce `snd-soc-kmb_platform`. Runtime signals include successful component registration, IRQ request only in PIO mode, valid PCM constraints, and working 8/16/48 kHz streams depending on selected DAI.
