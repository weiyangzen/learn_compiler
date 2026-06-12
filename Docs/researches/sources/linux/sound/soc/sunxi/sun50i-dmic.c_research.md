# Research: sources/linux/sound/soc/sunxi/sun50i-dmic.c

## Purpose
This file implements the Allwinner H6 `sun50i` digital microphone ASoC capture driver. It exposes a capture-only DAI for up to eight DMIC channels, configures sample rate, channel enables, FIFO sample packing, DMA parameters, per-channel capture volume controls, clocks, reset, and runtime PM.

## Important APIs and Data Structures
Runtime state is `struct sun50i_dmic_dev`, holding the module and bus clocks, optional reset, MMIO regmap, and RX DMA data. `struct dmic_rate` plus `dmic_rate_s[]` map ALSA sample rates to hardware sample-rate codes.

The ASoC entry points are `sun50i_dmic_startup()`, `sun50i_dmic_hw_params()`, `sun50i_dmic_trigger()`, and `sun50i_dmic_soc_dai_probe()` through `sun50i_dmic_dai_ops`. The driver registers `sun50i_dmic_component`, `sun50i_dmic_dai`, and DMAEngine PCM from `sun50i_dmic_probe()`.

## Control Flow
Probe allocates state, maps the MMIO resource, creates a 32-bit regmap, acquires `bus` and `mod` clocks, records the RX FIFO DMA address, deasserts the optional reset, registers the component/DAI, enables runtime PM, and registers DMAEngine PCM.

Startup rejects playback streams, flushes the RX FIFO, and resets the sample counter. `hw_params` programs channel count and HPF channel mask, selects 16-bit or 24-bit FIFO sample mode, chooses the module clock rate from the rate family, writes the hardware rate code, sets DMA bus width from physical sample width, and toggles the oversampling bit for rates at or above 24 kHz. Trigger enables or disables FIFO DRQ and global DMIC capture.

## Dependencies
The driver depends on platform devices, MMIO resources, regmap, common clock framework, optional reset controls, runtime PM, ASoC, DMAEngine PCM, PCM parameter helpers, and TLV control helpers.

## Integration Points
It matches `allwinner,sun50i-h6-dmic` and registers platform driver `sun50i-dmic`. Machine drivers use the DAI named `dmic`. DMA integrates through `snd_soc_dai_init_dma_data()` with RX data at `SUN50I_DMIC_DATA`, and ALSA users see four stereo-style capture volume controls covering channel pairs 0 through 3.

## Risks
The driver is capture-only and returns `-EINVAL` on playback attempts. The clock-rate family is fixed to 22.5792 MHz or 24.576 MHz; unsupported clock parents or rates fail `hw_params`. Channel enable uses `(1 << channels) - 1`, so channel limits must stay aligned with the DAI maximum. The regmap config contains a duplicated `.val_bits` assignment, harmless but noisy. Runtime PM fallback paths must balance clock enables on probe failures and remove.

## Test and Build Signals
Build signals are successful compilation with Sunxi ASoC, regmap MMIO, clocks, resets, and DMAEngine PCM enabled. Runtime signals include probe success with both clocks present, capture-only PCM registration, valid captures at 8 kHz through 48 kHz, correct 16-bit and 24-bit DMA widths, trigger-controlled DRQ/global enable, and suspend/resume balancing the `bus` and `mod` clocks.
