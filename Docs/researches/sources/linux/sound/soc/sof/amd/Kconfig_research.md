# Research: sources/linux/sound/soc/sof/amd/Kconfig

## Purpose
Defines SOF support for AMD ACP audio DSP platforms, including common ACP support and platform selectors for Renoir, Vangogh, Rembrandt, ACP6.3, ACP7.0/7.1, and SoundWire.

## Important APIs/Data Structures
Important symbols are `SND_SOC_SOF_AMD_TOPLEVEL`, `SND_SOC_SOF_AMD_COMMON`, `SND_SOC_SOF_AMD_RENOIR`, `SND_SOC_SOF_AMD_VANGOGH`, `SND_SOC_SOF_AMD_REMBRANDT`, `SND_SOC_SOF_AMD_ACP63`, `SND_SOC_SOF_AMD_ACP70`, and SoundWire/probes helper symbols.

## Control Flow
Platform options depend on PCI and AMD node support, then select `SND_SOC_SOF_AMD_COMMON`. The common option selects SOF core, IPC3, PCI device enumeration, Xtensa support, ACP probes, AMD ACPI matching, and optional ACPI.

## Dependencies
Depends on X86 or compile testing, PCI, AMD node support, and optionally ACPI/SoundWire.

## Integration Points
Feeds `sof/amd/Makefile`, where each platform symbol maps to a specific PCI wrapper plus DAI/ops file.

## Risks
SoundWire baseline can be selected by newer ACP platforms even if the full SoundWire driver is not enabled; runtime code must still handle absent controllers.

## Test/Build Signals
Expected build output includes `snd-sof-amd-acp` plus one or more selected platform modules.
