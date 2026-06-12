# Research: sources/linux/sound/ppc/tumbler_volume.h

## Purpose
This header provides static codec gain lookup tables used by `tumbler.c` to convert ALSA mixer indices into TAS3001c and TAS3004 register values. It contains no functions; its role is calibration data for volume, tone, and mixer controls.

## Important APIs and Data Structures
- `master_volume_table[]` maps the stereo master playback control range to 24-bit codec gain values.
- `treble_volume_table[]` and `bass_volume_table[]` map TAS3001c tone-control indices to 8-bit register values.
- `mixer_volume_table[]` maps PCM and Snapper mix controls to 24-bit gain values.
- `snapper_treble_volume_table[]` and `snapper_bass_volume_table[]` provide TAS3004-specific tone curves.

## Control Flow
There is no executable control flow. Callers use `ARRAY_SIZE()` to define ALSA control maximums, validate user mixer values, clamp out-of-range shadow values defensively, and serialize selected table entries into TAS register byte blocks.

## Dependencies
The header assumes inclusion from code that provides `ARRAY_SIZE()` and unsigned integer types from the kernel environment. Its only direct in-subset consumer is `sources/linux/sound/ppc/tumbler.c`.

## Integration Points
The lookup tables are tightly coupled to Tumbler/Snapper mixer control definitions. Changing table length changes ALSA-visible control ranges, and changing values changes the actual codec gain curve for master, PCM, bass, and treble controls.

## Risks
Because these are hardware calibration tables, accidental value or ordering changes can produce non-linear mixer behavior, clipped gain, inaudible low levels, or mismatched left/right serialization in caller code. There are no compile-time semantic checks beyond array syntax and size use by callers.

## Test and Build Signals
Successful build validates that the arrays are syntactically available to `tumbler.c`. Runtime validation is mixer behavior on TAS3001c/TAS3004 hardware: expected dB progression, sane max/min values, and correct restore after suspend/resume.
