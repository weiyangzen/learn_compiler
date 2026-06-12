# Research: sources/linux/sound/soc/tegra/tegra210_sfc.c

## Purpose
This file implements the Tegra210 sample frequency converter (SFC) ASoC component. It supports sample-rate conversion between a fixed table of rates, channel conversion controls, coefficient RAM loading, CIF setup, DAPM routing, and runtime PM regcache handling.

## Important APIs/Data Structures
The platform driver matches `"nvidia,tegra210-sfc"` and registers `SFC-RX-CIF` and `SFC-TX-CIF` DAIs. `struct tegra210_sfc` stores RX/TX mono/stereo conversion settings, input/output sample-rate table indices, and the regmap.

`tegra210_sfc_rates[]` maps supported rates to indices used in hardware frequency registers. The file contains many `coef_<in>to<out>` arrays, each with `TEGRA210_SFC_COEF_RAM_DEPTH` entries, and a two-dimensional `coef_addr_table` that maps input and output rate indices to a coefficient array, `BYPASS_CONV`, or `UNSUPP_CONV`.

Key helpers are `tegra210_sfc_write_coeff_ram()`, `tegra210_sfc_set_audio_cif()`, `tegra210_sfc_soft_reset()`, and `tegra210_sfc_rate_to_idx()`.

## Control Flow
Startup on the RX DAI disables coefficient RAM and soft-resets the SFC. RX `hw_params` converts the input sample rate to a hardware index, programs RX CIF, and writes `TEGRA210_SFC_RX_FREQ`. TX `hw_params` does the same for output rate and `TEGRA210_SFC_TX_FREQ`.

The TX DAPM widget has a PRE_PMU event calling `tegra210_sfc_init()`, which loads coefficient RAM based on the selected input/output indices. If the rates match, it bypasses coefficient loading; if the table marks the pair unsupported, it returns an error.

Runtime suspend/resume toggles regcache cache-only mode and syncs registers on resume.

## Dependencies
The file depends on Linux platform, regmap, runtime PM, ALSA SoC DAI/DAPM/control APIs, `tegra210_sfc.h`, and `tegra_cif.h`.

## Integration Points
SFC integrates with AHUB/XBAR through route names connecting `XBAR-TX` to RX and TX back to `XBAR-RX`. CIF programming includes user-configurable stereo-to-mono and mono-to-stereo conversion modes for both input and output paths.

## Risks
The coefficient table is large and manually indexed; a wrong table entry can silently program incorrect filter coefficients. `UNSUPP_CONV` is encoded as an error pointer and `BYPASS_CONV` as `NULL`, so all uses must preserve the `IS_ERR_OR_NULL()` convention. Only RX startup resets the block, so unusual stream ordering should be tested. Channel limits are two channels even though CIF code accepts the PCM channel count.

## Test/Build Signals
Build coverage should compile the large coefficient table and verify all rows have `TEGRA210_SFC_NUM_RATES` entries. Runtime tests should cover every supported input/output rate pair, unsupported pair error paths, same-rate bypass, S16/S24/S32 CIF setup, channel conversion controls, and DAPM PRE_PMU coefficient loading.
