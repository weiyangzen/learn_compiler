# Research: sources/linux/sound/soc/Makefile

## Purpose
This Makefile builds the ASoC core library, optional framework modules, tests, ACPI and USB helpers, and all enabled ASoC platform and utility subdirectories.

## Important APIs and Data Structures
- `snd-soc-core-y` aggregates core files such as `soc-core.o`, `soc-dapm.o`, `soc-card.o`, `soc-pcm.o`, and related framework objects.
- Conditional additions include `soc-compress.o`, `soc-topology.o`, `soc-generic-dmaengine-pcm.o`, and `soc-ac97.o`.
- Test objects are keyed by KUnit config symbols.
- `snd-soc-acpi-y := soc-acpi.o` builds the ACPI match helper module when enabled.
- `obj-$(CONFIG_SND_SOC)` descends into platform directories including `adi/` and `amd/`.

## Control Flow
Kbuild first composes `snd-soc-core.o` from mandatory and optional framework objects. It then adds standalone objects or modules for KUnit tests, ACPI, USB offload, codecs, generic drivers, platform directories, SOF, and SoundWire utilities according to configuration symbols.

## Dependencies
The rules depend on symbols from `sources/linux/sound/soc/Kconfig` and the existence of all listed subdirectories. Optional objects depend on corresponding source files and subsystems selected by Kconfig.

## Integration Points
This is the build counterpart to the ASoC Kconfig root. ADI and AMD source files in this work item are reached by the `obj-$(CONFIG_SND_SOC) += adi/` and `amd/` directory descent plus their local Makefiles.

## Risks
Adding a sourced Kconfig without matching Makefile descent, or vice versa, can produce selectable but unbuilt drivers or built code without visible config. Optional KUnit object comments indicate some historical naming churn, so test module changes should be checked carefully.

## Test and Build Signals
Useful signals are successful allmodconfig or targeted ASoC builds, correct inclusion of `snd-soc-core.o`, and local subdirectory builds for `adi/` and `amd/` only when `CONFIG_SND_SOC` is active.
