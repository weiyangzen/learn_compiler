# Research: sources/linux/sound/soc/codecs/cs42xx8.h

## Purpose

This header defines the public interface and register/bitfield map for the shared CS42448/CS42888 codec core and its bus drivers.

## Important APIs and Data Structures

- `struct cs42xx8_driver_data` carries the variant name and ADC count used by common probe and DAI registration.
- Export declarations provide `cs42xx8_pm`, `cs42448_data`, `cs42888_data`, `cs42xx8_regmap_config`, and `cs42xx8_probe()`.
- Register macros define the CS42xx8 address range from chip ID through MUTEC pin control.
- Bitfield macros cover chip ID/revision, power-down controls, functional modes, MFreq encodings, interface formats, ADC control, transition control, DAC mute, status, status masks, and MUTEC polarity/state.

## Control Flow

The header does not execute logic. It defines the shared contract used by `cs42xx8.c` and `cs42xx8-i2c.c` for variant selection, regmap creation, DAI clock/format writes, power control, and exported PM handling.

## Dependencies

The header requires kernel type declarations supplied by including source files for `struct device`, `struct regmap`, and `struct dev_pm_ops`. It is included by both the common codec core and I2C transport file.

## Integration Points

Transport drivers use the exported declarations to instantiate the common core. Machine-driver-visible behavior is indirectly shaped by register masks for DAI format, functional mode, and channel power controls.

## Risks

The macro set contains many hand-encoded shifts and masks; incorrect edits can corrupt packed register writes. `CS42XX8_FUNCMOD_MFREQ_*` macros shift based on speed-mode inputs and must stay consistent with the ratio table in the C file. The public `cs42xx8_probe()` signature takes a non-const variant pointer even though exported variant data is constant, so callers cast or pass compatible data carefully.

## Test and Build Signals

Successful compilation of `cs42xx8.c` and `cs42xx8-i2c.c` validates the public declarations. Runtime signals include correct variant matching, interface format programming, power-down bit control through DAPM, status register volatility, and PM use through `cs42xx8_pm`.
