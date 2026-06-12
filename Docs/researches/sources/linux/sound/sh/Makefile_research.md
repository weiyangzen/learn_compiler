# Research: sources/linux/sound/sh/Makefile

## Purpose
This Makefile maps SuperH ALSA Kconfig symbols to the driver objects built in `sound/sh`.

## Important APIs and Data Structures
- `snd-aica-y := aica.o` defines the AICA composite module object.
- `obj-$(CONFIG_SND_AICA) += snd-aica.o` builds the AICA driver when selected.
- `obj-$(CONFIG_SND_SH_DAC_AUDIO) += sh_dac_audio.o` builds the SuperH DAC driver directly.

## Control Flow
Kbuild expands each `obj-$(CONFIG_...)` line according to the final configuration. `SND_AICA=m` produces `snd-aica.ko`; `SND_AICA=y` links it built-in. The DAC driver follows the same built-in or module behavior through its direct object rule.

## Dependencies
The file depends on symbols declared in `sources/linux/sound/sh/Kconfig` and on Kbuild's composite object naming convention.

## Integration Points
It is included by the parent sound build when SuperH sound is enabled. Its object names must match module aliases and platform driver names in `aica.c` and `sh_dac_audio.c`.

## Risks
Renaming source files or Kconfig symbols without updating these rules would silently drop driver builds. The AICA composite name differs from the source filename, so module packaging and aliases should be checked when changing it.

## Test and Build Signals
Build logs should show `aica.o` linked into `snd-aica.o` for `CONFIG_SND_AICA` and `sh_dac_audio.o` for `CONFIG_SND_SH_DAC_AUDIO`. Disabled symbols should produce no SuperH sound objects.
