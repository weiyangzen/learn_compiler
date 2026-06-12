# Research: sources/linux/sound/soc/tegra/tegra186_asrc.c

## Purpose
This file implements the Tegra186/Tegra264 asynchronous sample-rate converter ASoC driver. It exposes ASRC input and output CIF DAIs, DAPM routing through XBAR-style endpoints, mixer controls for conversion ratios and thresholds, stream enable/reset handling, SoC-specific ARAM scratch setup, and runtime PM regcache management.

## Important APIs and Data Structures
The implementation uses `struct tegra186_asrc` and per-lane state from `tegra186_asrc.h`. Macros such as `ASRC_STREAM_REG()`, `IN_DAI()`, and `OUT_DAI()` generate per-stream register addresses and DAI definitions. `tegra186_asrc_set_audio_cif()` programs CIF channel and sample-width configuration through `tegra_set_cif()`.

Controls include per-lane ratio integer/fractional parts, ratio source selection, hardware compensation disable, and input/output thresholds. Regmap access is constrained by `tegra186_asrc_wr_reg()`, `tegra186_asrc_rd_reg()`, and `tegra186_asrc_volatile_reg()`.

## Control Flow
Probe allocates state, maps registers, creates a cached regmap, records SoC data, initializes global 32-bit fractional precision, seeds all lanes to software ratio 1.0 with default thresholds, registers the component and DAIs, then enables runtime PM.

Runtime resume re-enables cache access, writes the SoC ARAM scratch address, enables the global ASRC block, syncs the regcache, and reprograms software ratios followed by ratio-lock writes. Input `hw_params` writes RX threshold and RX CIF format. Output `hw_params` writes TX threshold and TX CIF format, enables or disables hardware ratio compensation, programs the ratio source, and writes/locks software ratio values when selected. DAPM output power-down triggers a stream soft reset.

## Dependencies
The driver depends on platform devices, MMIO, regmap with defaults and flat cache, runtime PM, ASoC controls/DAIs/DAPM, PCM params, `tegra_cif.h`, and OF match data for Tegra186 versus Tegra264 ARAM addresses.

## Integration Points
It matches `nvidia,tegra186-asrc` and `nvidia,tegra264-asrc`. It registers 13 DAIs: seven RX CIF DAIs and six TX CIF DAIs, with routes connecting RX/TX XBAR playback and capture paths. It integrates with Tegra AHUB-style audio graphs through those DAI and route names.

## Risks
Lane IDs are derived from DAI IDs and register offsets; off-by-one mistakes affect output lanes because TX DAIs start at array index 7 while hardware lanes start at 0. Software ratio writes are rejected when ARAD ratio source is selected. Runtime resume requires the prescribed global scratch/enable sequence before regcache sync. Control state cached in `asrc->lane[]` must stay synchronized with register writes, especially across PM cycles.

## Test and Build Signals
Build signals include successful compilation with `CONFIG_SND_SOC_TEGRA186_ASRC` and `tegra_cif` helpers. Runtime signals include component/DAI registration, visible ratio and threshold controls, successful 1-12 channel streams at 8-192 kHz, correct CIF programming for 16/24/32-bit formats, ASRC conversion with software and ARAD ratio sources, and suspend/resume preserving programmed ratios.
