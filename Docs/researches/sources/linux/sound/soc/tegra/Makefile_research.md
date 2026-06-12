# Research: sources/linux/sound/soc/tegra/Makefile

## Purpose
This Makefile maps Tegra ASoC Kconfig symbols to object files. It builds the common PCM layer, controller drivers, AHUB and processing blocks, and board/machine drivers.

## Important APIs and Data Structures
The file uses standard kernel `snd-soc-*.o := ...` composite object assignments and `obj-$(CONFIG_...) += ...` inclusion rules. Composite objects include common PCM, AC97, DAS, I2S, SPDIF, AHUB, DMIC, ASRC, DSPK, ADMAIF, MVC, SFC, AMX, ADX, mixer, OPE, and machine-driver objects.

## Control Flow
There is no executable runtime flow. During kbuild, enabled `CONFIG_SND_SOC_TEGRA*` symbols append their corresponding objects to the directory build. Composite object definitions determine which source files are linked into each module or built-in object.

## Dependencies
The Makefile depends on symbols declared in `Kconfig` and the presence of the listed C files in the Tegra ASoC directory. It also relies on kbuild conventions for composite module naming.

## Integration Points
It is the build integration point for files such as `tegra186_asrc.c`, `tegra186_dspk.c`, `tegra20_ac97.c`, `tegra20_das.c`, `tegra20_i2s.c`, and `tegra20_spdif.c`. Machine-driver object names map Kconfig selections to board-specific source files.

## Risks
If Kconfig and Makefile symbols diverge, a selected driver may not build or an object may become unreachable. Composite object names must remain stable for module aliases and dependencies. Adding a new Tegra audio block requires synchronized Kconfig and Makefile updates.

## Test and Build Signals
Build signals include `make M=sound/soc/tegra` compiling selected objects, all Kconfig-enabled modules producing expected `.ko` or built-in objects, and no stale object rules for removed files. Cross-checking `obj-$(CONFIG_...)` entries against Kconfig symbols catches integration drift.
