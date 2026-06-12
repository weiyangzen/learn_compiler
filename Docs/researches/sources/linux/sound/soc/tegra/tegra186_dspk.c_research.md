# Research: sources/linux/sound/soc/tegra/tegra186_dspk.c

## Purpose
This file implements the Tegra186 DSPK ASoC driver, a digital speaker/PDM output block. It exposes CIF and DAP playback DAIs, programs Tegra CIF format conversion, controls FIFO threshold, over-sampling ratio, channel selection, LR polarity, mono/stereo conversion, DSPK clock rate, and runtime PM.

## Important APIs and Data Structures
Runtime state is `struct tegra186_dspk`, defined in the companion header. ALSA controls are implemented by `tegra186_dspk_get_*()` and `tegra186_dspk_put_*()` helpers and exposed in `tegrat186_dspk_controls`. `tegra186_dspk_hw_params()` is the main DAI operation and uses `struct tegra_cif_conf` plus `tegra_set_cif()` to configure `TEGRA186_DSPK_RX_CIF_CTRL`.

The component driver `tegra186_dspk_cmpnt`, two DAI definitions, DAPM widgets, DAPM routes, and regmap access callbacks define the ASoC surface.

## Control Flow
Probe allocates state, sets defaults for OSR, LR select, stereo channel selection, and mono conversion, gets the `dspk` clock, maps registers, creates a cached regmap with defaults, registers the component/DAIs, and enables runtime PM.

Runtime resume enables the DSPK clock, leaves cache-only mode, and syncs regmap defaults and cached controls. `hw_params` validates channels and format, derives audio/client bit widths, clamps the RX FIFO threshold based on FIFO depth and channel count, configures mono/stereo conversion in CIF, sets the DSPK clock from OSR, sample rate, and the interface clock ratio, then writes core control fields for OSR, channel selection, and LR polarity.

## Dependencies
The driver depends on clocks, platform MMIO, regmap cache, runtime PM, ASoC component/DAI/DAPM/control APIs, PCM params, `tegra186_dspk.h`, and `tegra_cif.h`.

## Integration Points
It matches `nvidia,tegra186-dspk` and registers platform driver `tegra186-dspk`. DAPM routes connect `XBAR-TX` through `CIF-Playback`, `RX`, `DAP-Playback`, and `SPK`, making it usable in Tegra AHUB audio graphs.

## Risks
Clock programming depends on the selected OSR and sample rate; unsupported rates from the clock tree fail stream setup. FIFO threshold is stored as control state and clamped during `hw_params`, so users may see accepted values reduced silently. Channel select affects CIF client channel count and core control encoding. The controls are software-backed until `hw_params`, so changing them while streaming may not affect current hardware state until the next configuration.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_SND_SOC_TEGRA186_DSPK`. Runtime signals include visible DSPK controls, successful playback through CIF and DAP DAIs at 8-48 kHz, correct clock rates for OSR 32/64/128/256, valid mono/stereo conversion behavior, and suspend/resume restoring cached register state.
