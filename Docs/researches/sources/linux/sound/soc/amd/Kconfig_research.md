# Research: sources/linux/sound/soc/amd/Kconfig

## Purpose
This file defines the AMD ASoC configuration menu for older ACP DMA/machine drivers, platform generations such as Renoir, Vangogh, Yellow Carp, and Pink Sardine, shared ACP configuration selection, and SoundWire-capable newer ACP platforms.

## Important APIs and Data Structures
- `SND_SOC_AMD_ACP` enables the older ACP DMA platform driver.
- Machine-driver symbols include `SND_SOC_AMD_CZ_DA7219MX98357_MACH`, `SND_SOC_AMD_CZ_RT5645_MACH`, `SND_SOC_AMD_ST_ES8336_MACH`, `SND_SOC_AMD_RENOIR_MACH`, `SND_SOC_AMD_VANGOGH_MACH`, `SND_SOC_AMD_YC_MACH`, and `SND_SOC_AMD_PS_MACH`.
- Platform-generation symbols include `SND_SOC_AMD_ACP3x`, `SND_SOC_AMD_RENOIR`, `SND_SOC_AMD_ACP5x`, `SND_SOC_AMD_ACP6x`, and `SND_SOC_AMD_PS`.
- `SND_AMD_ACP_CONFIG` enables shared ACP driver-selection helpers and sources `sound/soc/amd/acp/Kconfig`.
- `SND_SOC_AMD_ACP63_TOPLEVEL`, `SND_SOC_AMD_SOUNDWIRE_LINK_BASELINE`, and `SND_SOC_AMD_SOUNDWIRE` gate newer SoundWire-capable support.

## Control Flow
Kconfig exposes AMD platform and machine options under the ASoC AMD menu. Selecting generation drivers pulls in common ACP configuration where needed. The nested `acp/Kconfig` introduces the newer common ACP modules. The ACP 6.3+ block conditionally exposes SoundWire and Pink Sardine support.

## Dependencies
Most options depend on x86, PCI, ACPI, I2C, GPIOLIB, SPI, CROS_EC, or SoundWire based on the target hardware. Codec dependencies are pulled in with `select` statements.

## Integration Points
The symbols here drive `sources/linux/sound/soc/amd/Makefile`, which builds legacy ACP DMA, machine drivers, generation subdirectories, shared config, common ACP modules, and Pink Sardine support.

## Risks
This file mixes legacy and newer ACP paths. Overlapping `select SND_AMD_ACP_CONFIG` and machine dependencies can accidentally enable both legacy and SOF/common paths if flags are wrong. Codec selects must match machine-driver DAI links or link registration fails at runtime.

## Test and Build Signals
Kconfig tests should cover old Carrizo/Stoney machine drivers, ACP3x/5x/6x generation builds, nested common ACP builds, and SoundWire configurations. Compile failures in `amd/`, `amd/acp/`, or generation subdirectories are strong signals of dependency drift.
