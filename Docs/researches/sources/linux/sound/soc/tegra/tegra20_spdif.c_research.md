# Research: sources/linux/sound/soc/tegra/tegra20_spdif.c

## Purpose
This file implements the Tegra20 SPDIF ASoC playback driver. It configures SPDIF packing and bit mode, FIFO threshold, output clock rate, DMA playback, runtime PM reset/clock sequencing, and optional sample-rate filtering for fixed parent clocks.

## Important APIs and Data Structures
Runtime state is `struct tegra20_spdif` from `tegra20_spdif.h`. DAI operations are `tegra20_spdif_probe()`, `tegra20_spdif_hw_params()`, `tegra20_spdif_trigger()`, and `tegra20_spdif_startup()`. Regmap callbacks classify SPDIF control/status, FIFO, channel-status, and user-data registers, with data/user registers marked precious.

## Control Flow
Probe allocates state, gets the reset and `out` clock, maps registers, creates regmap, records the playback DMA address at `TEGRA20_SPDIF_DATA_OUT`, enables runtime PM through devm, registers the component/DAI, and registers the devm Tegra PCM platform.

Runtime resume asserts reset, enables the output clock, deasserts reset, exits cache-only mode, marks the cache dirty, and syncs regmap state. `hw_params` accepts 16-bit little-endian playback, enables packed 16-bit mode, sets TX FIFO attention to four words, maps sample rate to the required SPDIF clock frequency, programs the clock, and warns if the resulting clock differs. Trigger toggles TX enable. Startup optionally adds fixed-parent-rate constraints for 32, 44.1, and 48 kHz.

## Dependencies
The driver depends on platform MMIO, reset controls, clocks, runtime PM, regmap, ASoC, DMAEngine PCM data structures, PCM params, device properties, and Tegra PCM platform helpers.

## Integration Points
It matches `nvidia,tegra20-spdif`, registers DAI `tegra20-spdif`, and integrates with Tegra PCM via DMA to the SPDIF data-out register. The fixed-parent-rate path is intended for shared audio PLL scenarios with I2S/HDMI audio.

## Risks
The DAI advertises only 32, 44.1, and 48 kHz even though `hw_params` contains clock mappings up to 192 kHz; advertised capabilities and code support may diverge. Only 16-bit little-endian packed playback is accepted. Precise HDMI/SPDIF behavior depends on clock accuracy and the shared PLL parent. The probe path is playback-only and does not configure capture despite register definitions for RX.

## Test and Build Signals
Build signals include successful compilation with Tegra PCM support. Runtime signals include probe with reset/clock resources, playback DMA setup, valid 16-bit playback at advertised rates, TX enable toggling on trigger, FIFO threshold programming, clock-rate warning absence or expected warning, and fixed-parent-rate constraints when the property is set.
