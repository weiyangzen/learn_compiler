# Research: sources/linux/sound/soc/amd/acp/Kconfig

## Purpose
This Kconfig file defines the newer common AMD ACP ASoC module set, including common PCI, PCM, I2S, PDM, ACPI machine, legacy machine, SOF machine, and SoundWire machine support for Renoir, Rembrandt, ACP 6.3, ACP 7.0, and related platforms.

## Important APIs and Data Structures
- `SND_SOC_AMD_ACP_COMMON` gates the common ACP module family.
- Internal module symbols include `SND_SOC_AMD_ACP_PDM`, `SND_SOC_AMD_ACP_LEGACY_COMMON`, `SND_SOC_AMD_ACP_I2S`, `SND_SOC_AMD_ACPI_MACH`, and `SND_SOC_AMD_ACP_PCM`.
- Platform support symbols include `SND_SOC_AMD_ACP_PCI`, `SND_AMD_ASOC_RENOIR`, `SND_AMD_ASOC_REMBRANDT`, `SND_AMD_ASOC_ACP63`, and `SND_AMD_ASOC_ACP70`.
- Machine symbols include `SND_SOC_AMD_MACH_COMMON`, `SND_SOC_AMD_LEGACY_MACH`, `SND_SOC_AMD_SOF_MACH`, `SND_SOC_AMD_SDW_MACH_COMMON`, `SND_SOC_AMD_SOF_SDW_MACH`, and `SND_SOC_AMD_LEGACY_SDW_MACH`.
- ACPI helper symbols include `SND_SOC_ACPI_AMD_MATCH`, `SND_SOC_ACPI_AMD_SDCA_QUIRKS`, and `SND_AMD_SOUNDWIRE_ACPI`.

## Control Flow
The parent AMD Kconfig sources this file after `SND_AMD_ACP_CONFIG`. When `SND_SOC_AMD_ACP_COMMON` is selected, it exposes platform and machine options that select the needed common PCM/I2S/PDM/legacy/ACPI modules. SoundWire machine options add SoundWire codecs and utility dependencies.

## Dependencies
Most options depend on X86, PCI, ACPI, AMD_NODE, I2C, or SoundWire. Codec dependencies are selected for common machine drivers, including RT5682, DMIC, RT1019, MAX98357A, NAU8825, NAU8821, MAX98388, and SoundWire codecs.

## Integration Points
Symbols here drive `sources/linux/sound/soc/amd/acp/Makefile`, which builds common ACP platform, I2S, PDM, PCI, ACPI, platform-generation, and machine-driver modules.

## Risks
The common ACP configuration uses many internal tristates and selects. Missing a selected common component can produce link-time failures or runtime missing DAI components. Broad codec selects for machine-common support increase build scope.

## Test and Build Signals
Kconfig and build tests should cover each platform option, legacy and SOF machine options, and SoundWire machine configurations. Successful module builds from `amd/acp/Makefile` are the main signal that dependencies are coherent.
