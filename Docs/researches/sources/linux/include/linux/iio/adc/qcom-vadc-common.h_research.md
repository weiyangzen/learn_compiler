# Research: sources/linux/include/linux/iio/adc/qcom-vadc-common.h

## Purpose
This header provides common Qualcomm VADC conversion, prescale, calibration, and scaling definitions for PMIC ADC drivers.

## Important APIs/Data Structures
It defines VADC constants, calibration graph representations, prescale ratios, scale functions, channel property structures, and declarations for converting raw ADC readings into physical units such as voltage and temperature.

## Control Flow
Driver probe parses per-channel properties, selects prescale and calibration graph data, then read paths call common scaling helpers after a raw conversion completes.

## Dependencies
The header depends on kernel integer types and IIO conventions used by Qualcomm PMIC ADC drivers.

## Integration Points
Qualcomm VADC and related PMIC ADC drivers use this common layer for channel setup, scale reporting, and processed read values consumed by thermal, power, and battery code.

## Risks
Mismatched prescale, calibration graph, or scale function selection yields plausible but wrong sensor values. Hardware generation differences must not be collapsed into one configuration.

## Test/Build Signals
Build Qualcomm VADC users. Runtime signals include known-voltage calibration tests, thermistor temperature checks, IIO raw/scale/processed reads, and firmware channel parsing validation.
