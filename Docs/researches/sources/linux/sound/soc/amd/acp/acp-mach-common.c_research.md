# Research: sources/linux/sound/soc/amd/acp/acp-mach-common.c

## Purpose
This file is the common ASoC machine-driver implementation for AMD ACP I2S/PDM cards. It centralizes codec-specific DAPM widgets, routes, jack setup, clock programming, hw_params callbacks, and DAI-link construction for both legacy ACP and SOF DSP machine drivers.

## Important APIs/Data Structures
The exported entry points are `acp_sofdsp_dai_links_create()` and `acp_legacy_dai_links_create()`, both in namespace `SND_SOC_AMD_MACH`. `acp_quirk_table` supplies DMI quirks for TDM mode and DMIC/BT BE remapping. Important local data includes `snd_soc_ops` blocks for RT5682, RT5682S, RT1019, MAX98360A, MAX98388, NAU8825, NAU8821, and DMIC, plus DAILINK component definitions for ACP CPU DAIs, SOF CPU DAIs, dummy codecs, and physical codecs.

## Control Flow
Codec init callbacks add DAPM controls/routes and jack handling. Startup callbacks constrain streams to board-supported rates/channels. hw_params callbacks program DAI format, PLL/sysclk, BCLK ratios, and TDM slots. The SOF link builder counts requested endpoints in `acp_card_drvdata`, allocates links, selects SOF CPU components, applies codec-specific init/ops, and handles the Steam Deck OLED DMIC/BT remap quirk. The legacy builder performs the same role for direct ACP platform components and also delegates ES83XX setup through `acp_mach_ops`.

## Dependencies
It depends on ASoC core APIs, DAPM, jack/input definitions, Linux DMI, codec headers for Realtek/Nuvoton parts, and `acp-mach.h` endpoint/driver-data definitions. It assumes platform names from the ACP generation drivers such as `acp_asoc_renoir.0`, `acp_asoc_rembrandt.0`, `acp_asoc_acp63.0`, and `acp_asoc_acp70.0`.

## Integration Points
`acp-sof-mach.c` and legacy ACPI machine drivers call the exported link builders. ACP PCI probing eventually selects a machine from ACPI tables, and the selected machine supplies `acp_card_drvdata`. ES83XX uses the operations callback path to plug board-specific behavior into this common file.

## Risks
This file is a high-risk integration hub: endpoint IDs, codec names, platform component names, and TDM slot masks must match firmware, ACPI, and codec drivers. The global jack objects and clock pointers are shared per codec family, so multi-card assumptions should be treated carefully. DMI quirks change BE IDs and can silently break topology expectations if applied to the wrong product.

## Test/Build Signals
Build signals include successful namespace imports from SOF/legacy machine modules and no missing codec symbol references. Runtime signals are card registration, correct DAPM controls, jack events, 48 kHz stream startup, PLL/sysclk success, and absence of `Failed to set dai fmt`, `set TDM slot err`, or route/control registration errors.
