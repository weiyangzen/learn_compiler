# Research: sources/linux/drivers/leds/rgb/Kconfig

## Purpose
This Kconfig file defines build-time configuration symbols for RGB and multicolor LED drivers under `drivers/leds/rgb`.

## Important APIs/Data Structures
It is structured under `if LEDS_CLASS_MULTICOLOR`, so all contained options depend on multicolor LED class support. Symbols include `LEDS_GROUP_MULTICOLOR`, `LEDS_KTD202X`, `LEDS_LP5812`, `LEDS_NCP5623`, `LEDS_PWM_MULTICOLOR`, `LEDS_QCOM_LPG`, and `LEDS_MT6370_RGB`.

## Control Flow
Kconfig has no runtime flow. At configuration time, each tristate option becomes available only when its dependencies are met. Some symbols select helper subsystems, for example `LEDS_KTD202X` selects `REGMAP_I2C` and `LEDS_MT6370_RGB` selects `LINEAR_RANGES`.

## Dependencies
Dependencies encode required buses and frameworks: I2C for KTD202x/LP5812/NCP5623, OF for group/NCP5623/QCOM LPG, PWM for PWM multicolor and QCOM LPG, SPMI for QCOM LPG, and `MFD_MT6370` for MT6370.

## Integration Points
The symbols are consumed by the sibling Makefile to build the corresponding object files. Help text documents module names and hardware scope for users configuring kernels.

## Risks
The whole file is hidden if `LEDS_CLASS_MULTICOLOR` is disabled, including drivers that may expose single-color channels in addition to multicolor behavior. Dependency errors here cause silent driver unavailability in kernel configuration.

## Test/Build Signals
Configuration tests should verify each symbol appears only with intended dependencies, can be built as built-in or module where supported, and maps to the expected module names in the Makefile.
