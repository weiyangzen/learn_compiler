# Research: sources/linux/sound/soc/tegra/tegra_audio_graph_card.c

## Purpose
This file implements an audio-graph-card based Tegra machine driver for newer Tegra APE platforms. It wraps the generic graph card utilities with Tegra-specific PLLA and PLLA_OUT0 rate selection before applying normal simple-card hardware parameters.

## Important APIs/data structures
`struct tegra_audio_priv` embeds `struct simple_util_priv` and stores `pll_a` and `plla_out0` clocks. `struct tegra_audio_cdata` provides per-SoC PLLA and PLLA_OUT0 rates for 8 kHz-family and 11.025 kHz-family sample rates. The important callbacks are `tegra_audio_graph_hw_params()`, `tegra_audio_graph_update_pll()`, `tegra_audio_graph_card_probe()`, and `tegra_audio_graph_probe()`.

## Control flow
Platform probe allocates private data, configures the generated card name and graph-card settings, marks component chaining and DPCM mode, and calls `audio_graph_parse_of()`. Card probe retrieves PLLA clocks and delegates to `graph_util_card_probe()`. On `hw_params()`, the driver checks whether the CPU DAI name looks like an I2S, DMIC, or DSPK endpoint; for those DAIs it selects PLL rates based on the sample-rate family, lowers PLLA_OUT0 if the divider would exceed 128, programs both clocks, then calls `simple_util_hw_params()`.

## Dependencies
The driver depends on ASoC graph-card/simple-card utilities, OF match data, the clock framework, `math64` division helpers, and DAI names that include `I2S`, `DMIC`, or `DSPK` when clock updates are needed.

## Integration points
Compatible strings select SoC data for Tegra210, Tegra186, Tegra238, and Tegra264 graph cards. Device tree audio graph endpoints describe the actual DAIs and codecs. The driver uses `snd_soc_pm_ops` and `simple_util_remove` for lifecycle integration.

## Risks
Clock updates are inferred from DAI driver names, which can miss renamed DAIs or match unexpected names. Unsupported sample rates fail early. The divider adjustment halves PLLA_OUT0 only once, so future low-rate configurations should be checked against hardware limits. Clock changes affect shared APE clocks while streams are being configured.

## Test/build signals
Build signals are the `tegra-audio-graph-card` platform driver and graph-card dependencies. Runtime signals include clock-get failures, unsupported-rate errors, PLL rate set failures, and `graph_util_card_probe()` failures. Functional tests should cover 44.1 kHz and 48 kHz families, low-rate I2S divider cases, and non-I2S links that should skip PLL updates.
