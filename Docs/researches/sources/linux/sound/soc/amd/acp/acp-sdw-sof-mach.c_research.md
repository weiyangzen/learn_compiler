# Research: sources/linux/sound/soc/amd/acp/acp-sdw-sof-mach.c

## Purpose
This file is the SOF-backed AMD SoundWire ASoC machine driver. It creates SoundWire backend links for SOF topology, adds optional ACP DMIC capture links, handles board quirks, and registers an `amd-soundwire` card under the `amd_sof_sdw` platform driver.

## Important APIs/Data Structures
Key routines include `create_sdw_dailink()`, `create_sdw_dailinks()`, `create_dmic_dailinks()`, `sof_card_dai_links_create()`, `mc_probe()`, and `mc_remove()`. The static `platform_component` names the SOF PCI component and may be treated as the platform side for generated links. The file uses `asoc_sdw_mc_private`, `amd_mc_ctx`, SoundWire endpoint/dailink structures, and `snd_soc_acpi_mach_params`.

## Control Flow
Probe allocates contexts, records the ACP revision, initializes `snd_soc_card`, applies DMI or module-parameter quirks, resets codec amp counters, creates DAI links, formats component metadata, and registers the card. DAI-link creation parses SoundWire endpoints, maps BE IDs to ACP CPU pin IDs, allocates CPU/codec/channel-map arrays, calls `asoc_sdw_init_dai_link()` with SOF-style no-pcm behavior, and runs endpoint-specific init hooks. DMIC link creation uses `acp-sof-dmic` and the SOF platform component.

## Dependencies
It depends on SoundWire utility APIs, ASoC card registration, Linux DMI, RT711 quirk constants, and pin mapping helpers from `soc_amd_sdw_common.h`.

## Integration Points
ACP63/ACP70 SoundWire SOF ACPI tables bind this file with `.drv_name = "amd_sof_sdw"` and supply topology/firmware filenames. The generated links are expected to match SOF topology backend names and CPU pins.

## Risks
SOF topology names and generated DAI names must stay synchronized. `platform_component` has a hard-coded PCI-style default name, so platform identity changes can break link registration. Link count and codec configuration accounting must match the SoundWire utility parser output.

## Test/Build Signals
Build requires `SND_SOC_SDW_UTILS` and `SND_SOC_AMD_SDW_MACH` imports. Runtime signals include successful SOF card registration, topology loading for the selected ACPI machine, expected SDW DAI names, optional DMIC link when ACPI or quirk requests it, and no invalid BE/link ID errors.
