# Research: sources/linux/sound/soc/amd/Makefile

## Purpose
This Makefile maps AMD ASoC Kconfig symbols to legacy ACP DMA, machine-driver, platform-generation, shared configuration, and Pink Sardine build targets.

## Important APIs and Data Structures
- Composite objects include `acp_audio_dma-y`, `snd-soc-acp-da7219mx98357-mach-y`, `snd-soc-acp-rt5645-mach-y`, `snd-soc-acp-es8336-mach-y`, `snd-soc-acp-rt5682-mach-y`, and `snd-acp-config-y`.
- `obj-$(CONFIG_SND_SOC_AMD_ACP)` builds `acp_audio_dma.o`.
- Machine symbols build the DA7219/MAX98357A, RT5645, ES8336, and RT5682 machine modules.
- Generation symbols descend into `raven/`, `renoir/`, `vangogh/`, `yc/`, `acp/`, and `ps/`.

## Control Flow
Kbuild composes each selected module from its listed object and descends into subdirectories according to enabled platform-generation symbols. `CONFIG_SND_AMD_ACP_CONFIG` both descends into `acp/` and builds the `snd-acp-config.o` helper module.

## Dependencies
The file depends on symbols from `sources/linux/sound/soc/amd/Kconfig` and source files in this directory plus AMD platform subdirectories.

## Integration Points
It is reached from the ASoC top-level Makefile when `CONFIG_SND_SOC` descends into `amd/`. The common ACP subdirectory Makefile is only reached when `SND_AMD_ACP_CONFIG` is enabled.

## Risks
The shared config symbol controls two separate build products, so disabling it removes both common ACP subdirectory support and ACPI machine-selection exports. Symbol/object mismatches would produce machine drivers that Kconfig exposes but Kbuild never emits.

## Test and Build Signals
Targeted module builds should produce `acp_audio_dma`, selected machine modules, `snd-acp-config`, and the right generation subdirectory modules. Disabled symbols should leave their objects unbuilt.
