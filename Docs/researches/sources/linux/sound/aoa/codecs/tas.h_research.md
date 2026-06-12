# Research: sources/linux/sound/aoa/codecs/tas.h

## Purpose
Defines TAS codec register constants and helper declarations used by the TAS driver.

## Important APIs/Data Structures
Provides symbolic register addresses, register lengths/fields, and constants for TAS volume, mixer, DRC, and control programming.

## Control Flow
No runtime flow; it is a compile-time contract between `tas.c` and the TAS hardware layout.

## Dependencies
Included by `tas.c` alongside TAS table headers.

## Integration Points
Allows `tas.c` to use named registers and fields when writing I2C data.

## Risks
Incorrect constants can affect mute, volume, capture routing, DRC, or reset behavior. Keep table/control ranges aligned with these definitions.

## Test/Build Signals
Compile signal is TAS driver inclusion; runtime signal is correctly applied TAS mixer and stream controls.
