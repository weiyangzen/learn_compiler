# Research: sources/linux/sound/soc/amd/acp/acp-mach.h

## Purpose
This header defines the shared machine-driver contract used by AMD ACP legacy and SOF machine-card files. It gives common code a compact way to describe endpoint choices, codec choices, optional board operations, quirks, and card-private state.

## Important APIs/Data Structures
`enum be_id` names backend link IDs for headset, amplifier, DMIC, and Bluetooth. `enum cpu_endpoints` maps abstract endpoints to I2S HS/SP/BT and DMIC. `enum codec_endpoints` maps supported codecs such as RT5682, RT1019, MAX98360A, NAU8825, NAU8821, MAX98388, and ES83XX. `struct acp_mach_ops` provides optional hooks for board probe, link configuration, widget configuration, suspend, and resume. `struct acp_card_drvdata` stores endpoint IDs, codec IDs, DAI format, ACP revision, clock handles, ACPI machine pointer, and machine-private data.

## Control Flow
Machine drivers populate `acp_card_drvdata`, attach it to `snd_soc_card->drvdata`, then call common link creation. Inline helpers such as `acp_ops_probe()` and `acp_ops_configure_link()` call optional hooks only when present and otherwise return a nonzero sentinel.

## Dependencies
The header depends on ALSA/ASoC core, jack, DAPM, PCM params, Linux input, module support, and `acp_common.h` PCI revision IDs. It declares `acp_sofdsp_dai_links_create()`, `acp_legacy_dai_links_create()`, and the exported DMI quirk table supplied by `acp-mach-common.c`.

## Integration Points
`acp-sof-mach.c`, `acp-mach-common.c`, and `acp3x-es83xx.c` use this header directly. The endpoint and codec IDs are the coupling layer between ACPI match tables, machine-card descriptors, and common DAI-link generation.

## Risks
The integer enum values become implicit ABI inside the local driver stack; changing their order can misroute CPU or codec endpoints. The inline hook helpers return `1` when a hook is missing, so callers must explicitly know whether nonzero means unsupported or failure.

## Test/Build Signals
Compile-time success requires all users to include compatible ASoC headers and define referenced codec IDs. Runtime validation is indirect: correct card registration and expected DAI links show that `acp_card_drvdata` was interpreted correctly.
