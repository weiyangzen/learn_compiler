# Research: sources/linux/sound/soc/amd/acp/Makefile

## Purpose
This Makefile builds the newer common AMD ACP ASoC modules, platform-generation drivers, ACPI matching helpers, and machine drivers.

## Important APIs and Data Structures
- Common modules include `snd-acp-pcm`, `snd-acp-i2s`, `snd-acp-pdm`, `snd-acp-legacy-common`, `snd-acp-pci`, `snd-amd-sdw-acpi`, and `snd-amd-acpi-mach`.
- Platform modules include `snd-acp-renoir`, `snd-acp-rembrandt`, `snd-acp63`, and `snd-acp70`.
- Machine modules include `snd-acp-mach`, `snd-acp-legacy-mach`, `snd-acp-sof-mach`, SoundWire machine modules, and ACPI match/quirk modules.
- `snd-acp-legacy-mach-y` combines `acp-legacy-mach.o` with `acp3x-es83xx/acp3x-es83xx.o`.

## Control Flow
Kbuild composes each module from the listed object files and includes it according to the corresponding Kconfig symbol. Platform, machine, ACPI, and SoundWire components are independently selectable through the nested ACP Kconfig.

## Dependencies
The rules depend on symbols from `sources/linux/sound/soc/amd/acp/Kconfig` and source files in this directory and its `acp3x-es83xx` subdirectory.

## Integration Points
This Makefile is reached from `sources/linux/sound/soc/amd/Makefile` when `CONFIG_SND_AMD_ACP_CONFIG` descends into `acp/`. It links the `acp-i2s.c`, `acp-legacy-common.c`, and `acp-legacy-mach.c` files from this work item into their modules.

## Risks
Several modules import/export symbol namespaces, so object grouping must remain aligned with namespace users. If Kconfig selects a machine driver without its common module dependencies, module loading can fail despite successful compilation.

## Test and Build Signals
Targeted builds should produce common ACP modules for PCM/I2S/PDM/legacy-common, generation modules for Renoir/Rembrandt/ACP63/ACP70, and selected machine modules. Module namespace warnings are important signals for dependency mistakes.
