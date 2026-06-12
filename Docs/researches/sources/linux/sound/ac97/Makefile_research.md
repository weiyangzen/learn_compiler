# Research: sources/linux/sound/ac97/Makefile

## Purpose
Builds the newer AC97 bus module/object.

## Important APIs/Data Structures
Defines aggregate target `ac97.o` with mandatory `bus.o codec.o` and optional `snd_ac97_compat.o`.

## Control Flow
Kbuild includes the object when `CONFIG_AC97_BUS_NEW` is enabled and appends compatibility source when `CONFIG_AC97_BUS_COMPAT` is true.

## Dependencies
Depends on local AC97 sources and Kconfig symbols from `sound/ac97/Kconfig`.

## Integration Points
Included by top-level `sound/Makefile` through `obj-$(CONFIG_AC97_BUS_NEW) += ac97/`.

## Risks
Compatibility source selection changes exported `snd_ac97_reset()` behavior for legacy ALSA/Soc users.

## Test/Build Signals
Successful builds produce `sound/ac97/ac97.o` with the expected constituent objects.
