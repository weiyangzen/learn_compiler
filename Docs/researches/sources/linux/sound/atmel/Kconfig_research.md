# Research: sources/linux/sound/atmel/Kconfig

## Purpose
`sound/atmel/Kconfig` declares the legacy ALSA Atmel AC97 controller driver option for AT91 platforms.

## Important APIs/Data Structures
- The menu is titled `Atmel devices (AT91)` and depends on `ARCH_AT91`.
- `SND_ATMEL_AC97C` is a tristate option for the Atmel AC97 Controller driver.
- The option selects `SND_PCM` and `SND_AC97_CODEC`.
- The help text identifies it as the ALSA sound driver for the Atmel AC97 controller.

## Control Flow
Kconfig displays the menu only for AT91 architecture builds. If the user or another config selects `SND_ATMEL_AC97C`, Kbuild includes the Atmel AC97C driver as built-in or module according to the tristate value.

## Dependencies
- AT91 architecture support.
- ALSA PCM and AC97 codec core symbols.
- `sound/atmel/Makefile` consumes `CONFIG_SND_ATMEL_AC97C`.

## Integration Points
- Controls compilation of `snd-atmel-ac97c.o` from `ac97c.c`.
- The driver integrates with platform devices matching the Atmel AC97C controller and its device-tree compatible string.

## Risks
- The menu depends on `ARCH_AT91`, and the config also depends on `ARCH_AT91`; non-AT91 test builds will not cover this driver.
- This is a legacy ALSA driver, so overlap with ASoC support must be handled by platform configuration.

## Test/Build Signals
- `CONFIG_SND_ATMEL_AC97C=m` should build `snd-atmel-ac97c.ko`.
- Enabling the symbol should also enable required ALSA PCM and AC97 codec support.
- AT91 defconfig/allmodconfig builds provide the primary build coverage.
