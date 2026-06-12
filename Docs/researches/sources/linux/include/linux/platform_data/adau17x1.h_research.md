# Research: sources/linux/include/linux/platform_data/adau17x1.h

## Purpose
Defines platform data for ADAU17x1-family audio codecs, especially ADAU1761 and ADAU1781 input, output, jack-detect, digital-mic, and mic-bias options.

## Important APIs/Data Structures
Enums cover mic-bias voltage, ADAU1761 JACKDET/MICIN pin mode, jack-detect debounce time, and output mode. `struct adau1761_platform_data` configures input differential mode, line/headphone output modes, jack-detect behavior, polarity, and mic bias. `struct adau1781_platform_data` configures left/right differential inputs, digital mic use, and mic bias.

## Control Flow
Codec drivers consume the platform data during probe to program pin modes, input topology, output topology, debounce, and bias settings.

## Dependencies
No includes are present; `bool` must already be available.

## Integration Points
Used by ASoC codec drivers and board files for Analog Devices ADAU codec variants.

## Risks
Several fields only apply to one codec variant. Incorrect jack-detect mode or active-low setting can invert event reporting; incorrect output mode can mismatch board analog design.

## Test/Build Signals
Build ASoC codec users and validate DAPM routes, jack detection, input capture, playback output mode, and mic-bias voltage on target hardware.
