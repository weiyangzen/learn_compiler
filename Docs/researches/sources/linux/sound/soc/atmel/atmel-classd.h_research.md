# Research: sources/linux/sound/soc/atmel/atmel-classd.h

## Purpose
This header defines the SAMA5D2 CLASSD amplifier register offsets, field values, masks, and shifts used by `atmel-classd.c`.

## Important APIs and Data Structures
The file exports macros for `CLASSD_CR`, `CLASSD_MR`, `CLASSD_INTPMR`, `CLASSD_INTSR`, `CLASSD_THR`, interrupt registers, and write-protect register offsets. Important fields cover reset, left/right enable and mute, PWM type, non-overlap timing, attenuation, DSP clock frequency, deemphasis, channel swap, frame/sample-rate encoding, EQ presets, and mono mode.

## Control Flow
There is no executable control flow. The driver combines masks and shifts from this header with regmap update operations to initialize hardware, change mixer controls, configure sample-rate-dependent DSP fields, and enable or mute outputs.

## Dependencies
The header has no includes beyond its guard in this snapshot. It is semantically tied to the CLASSD hardware register map and to ASoC control code in `atmel-classd.c`.

## Integration Points
`atmel-classd.c` includes this header for all CLASSD register programming. ALSA controls map directly to fields such as `CLASSD_INTPMR_ATTL`, `ATTR`, `DEEMP`, `SWAP`, `MONO`, `MONO_MODE`, and `EQCFG`.

## Risks
Macros are raw integer masks and shifts rather than typed field helpers, so callers must combine them correctly. Any drift from the hardware manual changes user-visible audio behavior such as gain, mute, PWM topology, or sample-rate setup.

## Test and Build Signals
Build signals are successful compilation of `atmel-classd.c` with all macros resolved. Runtime signals are correct CLASSD reset/configuration, ALSA controls reading and writing expected fields, and playback enabling `CLASSD_MR` bits without register-map errors.
