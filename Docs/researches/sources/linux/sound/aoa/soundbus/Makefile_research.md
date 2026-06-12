# Research: sources/linux/sound/aoa/soundbus/Makefile

## Purpose
Builds the generic Apple Soundbus module and optional I2S subdirectory.

## Important APIs/Data Structures
Aggregates `snd-aoa-soundbus.o` from `core.o sysfs.o` and descends into `i2sbus/` for `CONFIG_SND_AOA_SOUNDBUS_I2S`.

## Control Flow
Kbuild includes generic soundbus for `SND_AOA_SOUNDBUS` and I2S support for `SND_AOA_SOUNDBUS_I2S`.

## Dependencies
Depends on soundbus core/sysfs sources and optional I2S Makefile.

## Integration Points
Entered from AOA top-level Makefile; exports soundbus APIs used by the layout fabric and I2S bus code.

## Risks
The Makefile references `sysfs.o`, which is outside this work item but required for the aggregate object.

## Test/Build Signals
Build output is `snd-aoa-soundbus.o` plus `i2sbus` objects when selected.
