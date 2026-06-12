# Research: sources/linux/sound/aoa/codecs/onyx.h

## Purpose
Defines Onyx/PCM3052 register addresses and bit masks used by the codec driver.

## Important APIs/Data Structures
Provides register constants such as codec control/status addresses and field masks for DAC/ADC control, digital audio settings, SPDIF, and reset/power behavior.

## Control Flow
No runtime flow; constants are consumed by `onyx.c` register read/write and bit-update operations.

## Dependencies
Depends only on C preprocessor inclusion by the Onyx driver.

## Integration Points
Couples the symbolic control names in `onyx.c` to hardware register layout.

## Risks
Incorrect bit definitions can silently misprogram audio routing, mute, SPDIF, or power state. Changes must be checked against the hardware data sheet and existing driver expectations.

## Test/Build Signals
Compile signal is `onyx.c` using the macros. Runtime signal is correct hardware behavior for controls and stream setup.
