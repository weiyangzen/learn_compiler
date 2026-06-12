# Research: sources/linux/sound/soc/tegra/tegra30_i2s.c

## Purpose
This file implements the Tegra30/Tegra124 I2S CPU DAI driver. It binds an MMIO I2S block to ASoC, configures I2S framing and clocks, routes the block through the Tegra AHUB FIFOs, and registers a DMA-backed PCM platform with channel names allocated from AHUB.

## Important APIs/data structures
The central object is `struct tegra30_i2s`, populated during platform probe with a regmap, one clock, AHUB CIF IDs, FIFO DMA data, and a copied `snd_soc_dai_driver`. The DAI callbacks are `tegra30_i2s_set_fmt()`, `tegra30_i2s_hw_params()`, `tegra30_i2s_trigger()`, and `tegra30_i2s_set_tdm()`. `tegra30_i2s_soc_data` abstracts the CIF programming function so Tegra30 and Tegra124 can use different AHUB CIF encoders.

## Control flow
Probe allocates driver state, reads `nvidia,ahub-cif-ids`, maps registers, initializes regmap cache-only mode, enables runtime PM, allocates AHUB TX/RX FIFOs, wires AHUB routes, registers the DAI component, then registers the PCM platform with playback/capture DMA channel names. Runtime resume enables the I2S clock and syncs cached registers; suspend switches regmap back to cache-only and disables the clock. `hw_params()` accepts only stereo S16_LE, calculates the I2S clock and timing bit count, writes CIF format fields, and sets one-bit data offsets. Triggers enable or disable AHUB FIFO flow and the corresponding I2S transfer bit.

## Dependencies
The driver depends on ASoC core, dmaengine PCM, regmap MMIO, runtime PM, clocks, OF match data, and Tegra AHUB helpers from `tegra30_ahub.h`. PCM registration depends on `tegra_pcm_platform_register_with_chan_names()`.

## Integration points
Device tree supplies compatible strings and AHUB CIF IDs. Machine drivers connect this CPU DAI to codecs. AHUB routing connects playback FIFO to the I2S RX CIF and capture FIFO to the I2S TX CIF. The DAI exposes symmetric stereo rates from 8 kHz to 96 kHz.

## Risks
Format support is intentionally narrow: only two-channel S16_LE works. Error unwinding must keep AHUB route/FIFO ownership balanced. `pm_runtime_get_sync()` return values are not checked in format/TDM paths. Incorrect CIF IDs or AHUB route direction would produce silent audio or DMA failures.

## Test/build signals
Build coverage comes from the Tegra I2S Kconfig object that compiles this file with AHUB and PCM helpers. Runtime signals are probe errors such as FIFO allocation, route, DAI registration, PCM registration, and clock-rate failures. Functional tests should cover playback, capture, suspend/resume, TDM slot programming, and invalid channel/format rejection.
