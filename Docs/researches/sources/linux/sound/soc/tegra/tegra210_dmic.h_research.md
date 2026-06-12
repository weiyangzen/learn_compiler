# Research: sources/linux/sound/soc/tegra/tegra210_dmic.h

## Purpose
This header defines Tegra210 DMIC register offsets, control bit fields, OSR/gain constants, control enums, and the runtime state structure used by the DMIC ASoC driver.

## Important APIs/Data Structures
- Register constants for TX status/interrupt/CIF, enable/reset/clock/status, main control, debug control, DCR coefficient, LP filter gain, and LP biquad coefficients.
- Control field masks and shifts for channel select, LR polarity, and oversampling ratio.
- `DMIC_OSR_FACTOR`: base multiplier of 64 used to derive DMIC clock rate.
- `DEFAULT_GAIN_Q23` and `MAX_BOOST_GAIN`: gain representation and mixer-control limit.
- `enum tegra_dmic_ch_select`: left, right, or stereo capture selection.
- `enum tegra_dmic_osr`: OSR 64, 128, or 256.
- `enum tegra_dmic_lrsel`: LR polarity selection.
- `struct tegra210_dmic`: clock, regmap, and user-control state.

## Control Flow
The header is declarative. `tegra210_dmic.c` uses the offsets and masks to validate regmap access, program `TEGRA210_DMIC_CTRL`, calculate clock/gain behavior, and expose user controls backed by the enum values.

## Dependencies
- Consumed by the DMIC C file with Linux clock/regmap and ALSA SoC includes.
- Uses hardware register semantics expected by Tegra CIF output programming.

## Integration Points
- The channel-select enum maps directly to CIF client channel decisions in `hw_params`.
- OSR enum values are used as a shift applied to the base OSR factor, so enum ordering is part of the clock formula.
- LP filter defaults and gain constant support the boost-gain mixer control in the C file.

## Risks
- Reordering OSR enum values would change clock-rate calculation.
- The channel select value is written as `ch_select + 1`; enum values must remain aligned with hardware encoding.
- Max boost gain is a large user-visible bound and should remain consistent with gain register range and scaling.

## Test/Build Signals
- Build checks all register names and enum constants through the DMIC implementation.
- Runtime tests should verify that each enum control writes the expected field value and produces valid CIF channel programming.
- Clock tests should confirm OSR enum values map to 64x, 128x, and 256x sample-rate multipliers.
