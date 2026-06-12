# Research: sources/linux/sound/atmel/Makefile

## Purpose
`sound/atmel/Makefile` maps the Atmel AC97C Kconfig symbol to its ALSA driver object.

## Important APIs/Data Structures
- `snd-atmel-ac97c-y := ac97c.o` defines the composite object contents.
- `obj-$(CONFIG_SND_ATMEL_AC97C) += snd-atmel-ac97c.o` builds the driver when the config symbol is enabled.

## Control Flow
Kbuild evaluates `CONFIG_SND_ATMEL_AC97C`; if it is `y` or `m`, it compiles `ac97c.o` and links it into the `snd-atmel-ac97c` built-in or module object.

## Dependencies
- `CONFIG_SND_ATMEL_AC97C` from `sound/atmel/Kconfig`.
- Source file `ac97c.c`.
- ALSA PCM and AC97 codec support selected by Kconfig.

## Integration Points
- Produces the loadable module or built-in object for the Atmel AC97 controller platform driver.
- The resulting object contains the platform driver registration from `ac97c.c`.

## Risks
- Single-object composite means any build break in `ac97c.c` disables the entire driver.
- No conditional sub-objects or per-file flags are available here for platform variants.

## Test/Build Signals
- `CONFIG_SND_ATMEL_AC97C=y` should place the object in built-in audio objects.
- `CONFIG_SND_ATMEL_AC97C=m` should produce `snd-atmel-ac97c.ko`.
- `CONFIG_SND_ATMEL_AC97C=n` should compile nothing from this directory.
