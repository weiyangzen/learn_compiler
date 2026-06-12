# Research: sources/linux/sound/soc/amd/acp/acp-sdw-legacy-mach.c

## Purpose
This file is the generic legacy, non-SOF AMD SoundWire ASoC machine driver. It parses SoundWire endpoint descriptions from ACPI/SoundWire utilities, creates backend DAI links, optionally adds an ACP DMIC link, applies board quirks, and registers the resulting `snd_soc_card`.

## Important APIs/Data Structures
Important routines are `create_sdw_dailink()`, `create_sdw_dailinks()`, `create_dmic_dailinks()`, `soc_card_dai_links_create()`, `mc_probe()`, and `mc_remove()`. It uses `struct asoc_sdw_mc_private`, `struct amd_mc_ctx`, `struct asoc_sdw_dailink`, `struct asoc_sdw_endpoint`, `snd_soc_codec_conf`, and `snd_soc_dai_link`. `soc_sdw_quirk` encodes jack source, ACP DMIC, and codec-speaker options.

## Control Flow
Probe allocates AMD and SoundWire machine contexts, sets ACP revision and card metadata, applies DMI/module-param quirks, resets codec amp counters, creates DAI links, builds component strings, and registers the card. Link creation counts endpoints, parses them into grouped DAI links, maps each SoundWire BE ID to an ACP CPU pin using ACP63/ACP70 helpers, builds CPU and codec components, initializes links through SoundWire utility helpers, and marks links nonatomic. Removal calls the SoundWire dailink exit loop.

## Dependencies
It depends on Linux DMI, SoundWire type definitions, `sound/soc_sdw_utils.h` through `soc_amd_sdw_common.h`, Realtek RT711 jack constants, and the common ACP SoundWire pin mapping helpers.

## Integration Points
ACPI match tables use `.drv_name = "amd_sdw"` to bind this driver. It integrates with ACP PS SoundWire DMA through platform component `amd_ps_sdw_dma.0` and with ACP PDM DMA through `acp_ps_pdm_dma.0` when `ASOC_SDW_ACP_DMIC` is enabled.

## Risks
The CPU pin mapping expression around `ffs()` is subtle and must match endpoint link masks. DMI quirks and `quirk_override` affect whether internal DMIC and codec speakers are exposed. Link/component counts are precomputed; mismatches trigger warnings or missing routes.

## Test/Build Signals
Build requires `SND_SOC_SDW_UTILS` and `SND_SOC_AMD_SDW_MACH` imports. Runtime signals include card name `amd-soundwire`, correct `cfg-amp`/DMIC component strings, valid SDW stream names, no invalid BE/link ID errors, and successful cleanup on remove.
