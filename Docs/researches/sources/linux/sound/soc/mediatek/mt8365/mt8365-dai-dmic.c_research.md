# Research: sources/linux/sound/soc/mediatek/mt8365/mt8365-dai-dmic.c

## Purpose

This file implements the MT8365 digital microphone backend DAI. It selects the DMIC register block based on channel count, configures voice mode and clocking, manages DMIC clock gates and the shared ADDA clock-divider state, exposes DMIC controls/routes, initializes DMIC private data from device tree, and registers the `DMIC` capture DAI.

## Important APIs/Data Structures

- `struct mt8365_dmic_data` stores two-wire mode, clock phase selections, IIR state/mode fields, current DMIC mode, and channel count.
- `get_chan_reg()` maps channel counts 1-2, 3-4, 5-6, and 7-8 to DMIC0 through DMIC3 uplink source control registers.
- `audio_dmic_adda_enable()` and `audio_dmic_adda_disable()` coordinate shared ADDA-on state and the DMIC clock-divider bit.
- `mt8365_dai_configure_dmic()` builds the DMIC configuration value from private mode data, symmetric rate, and symmetric channel count.
- `mt8365_dai_enable_dmic()` and `mt8365_dai_disable_dmic()` toggle channel/source enable bits for the selected DMIC block.
- `mt8365_afe_dmic_ops` implements startup, shutdown, and prepare.
- `mtk_dai_dmic_controls[]`, widgets, routes, and `mtk_dai_dmic_driver[]` define ALSA controls and the capture DAI.

## Control Flow

Registration allocates a sub-DAI descriptor, attaches the DMIC DAI/control/widget/route arrays, then initializes private data. Private initialization allocates `struct mt8365_dmic_data`, reads `mediatek,dmic-mode`, and defaults clock phase selections for non-two-wire mode.

Startup enables the main AFE clock, enables all four DMIC ADC top clock gates, and enables the shared ADDA DMIC clock-divider path. Prepare configures the DMIC block for the active symmetric channel count and rate, stores the channel count, then enables source and channel bits. Shutdown disables the selected DMIC block, disables the ADDA DMIC clock-divider path, waits at least 125 us before clock-gate shutdown, disables the four DMIC top gates, and disables the main AFE clock.

## Dependencies

The file depends on MT8365 clock/common headers, regmap, ALSA SoC/PCM APIs, OF property access through the AFE device node, and ADDA-on helpers implemented by the ADDA DAI file. Register masks and field helpers are provided by included MT8365 definitions.

## Integration Points

- The platform probe calls `mt8365_dai_dmic_register()` as one of the sub-DAI callbacks.
- DMIC capture routes feed I/O nodes `I14` through `I21`, which are also used by the central memif routing matrix.
- DMIC startup/shutdown shares main AFE clock and top CG reference-counting with the rest of the MT8365 platform.
- ADDA integration is required for `AFE_ADDA_UL_DL_DMIC_CLKDIV_ON` and shared ADDA AFE-on lifetime.

## Risks

- `mt8365_dai_dmic_prepare()` ignores the return value from `mt8365_dai_configure_dmic()`, so unsupported rates or invalid channel counts may fail silently before enable.
- The DAI advertises 16, 32, and 48 kHz capture, but the configuration switch also accepts 8 kHz; advertised capabilities and register programming are not identical.
- `get_chan_reg()` is based on channel count, so odd channel counts select the same register as the next even count; callers must ensure hardware routing matches that convention.
- IIR controls are bound to the DMIC0 register only, which may not affect DMIC1-3 paths selected for higher channel counts.
- Like ADDA, this code depends on shared reference counts being balanced across concurrent users.

## Test/Build Signals

- Build validates linkage against ADDA-on helpers and MT8365 clock helpers.
- Device-tree probe should be tested with and without `mediatek,dmic-mode` to verify default two-wire/phase behavior.
- Runtime capture tests should cover 1-8 channels, especially boundaries 2/3, 4/5, and 6/7 where the selected DMIC register block changes.
- Shutdown tests should watch for stuck clocks or capture underruns around the required delay before clock-gate disable.
