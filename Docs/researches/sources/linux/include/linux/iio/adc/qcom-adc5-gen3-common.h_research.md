# Research: sources/linux/include/linux/iio/adc/qcom-adc5-gen3-common.h

## Purpose
This header defines common data and helper APIs for Qualcomm ADC5 generation 3 drivers.

## Important APIs/Data Structures
The file provides ADC5 gen3 scaling, channel property, prescale, calibration, and conversion helper declarations used by PMIC ADC drivers. It defines constants and structs for channel configuration, decimation, averaging, calibration type, hardware settle timing, and ADC graph/scaling data.

## Control Flow
Drivers parse channel properties, configure ADC channel parameters, trigger conversions in implementation code, and use common scaling helpers to convert raw ADC codes into temperature, voltage, or processed units.

## Dependencies
It depends on IIO channel definitions, kernel types, and Qualcomm ADC common conventions. The exact implementation lives outside this header.

## Integration Points
Qualcomm PMIC ADC5 gen3 frontend drivers, thermal sensors, voltage monitors, and IIO read_raw/read_processed paths use these common declarations.

## Risks
Scaling errors can produce incorrect voltage or temperature readings. Channel configuration must match PMIC hardware tables. Calibration and prescale settings are hardware-specific and easy to mix between generations.

## Test/Build Signals
Build Qualcomm ADC5 gen3 drivers. Runtime signals include firmware channel parsing, raw conversions, processed scale checks against known references, and thermal/voltage monitor sanity tests.
