# Research: sources/linux/sound/soc/amd/acp/acp-sof-mach.c

## Purpose
This file implements the platform machine driver for non-SoundWire AMD ACP SOF boards. It maps platform device IDs to `acp_card_drvdata` templates and asks the common machine code to generate SOF DSP backend DAI links.

## Important APIs/Data Structures
Static `acp_card_drvdata` instances describe supported board combinations: RT5682+RT1019, RT5682+MAX98360A, RT5682S variants, NAU8825+MAX98360A, RT5682S HS+RT1019, and NAU8821+MAX98388. The main callback is `acp_sof_probe()`. `board_ids[]` maps platform names to driver data.

## Control Flow
Probe allocates a `snd_soc_card`, names it from the platform ID, attaches the selected card driver data, applies the DMI TDM quirk, copies the ACP subsystem revision from ACPI machine params, calls `acp_sofdsp_dai_links_create()`, and registers the card. The platform driver binds under `.name = "sof_mach"` and uses `snd_soc_pm_ops`.

## Dependencies
It depends on `acp-mach.h`, ASoC card APIs, DMI, platform-device IDs, and the common machine module exported namespace `SND_SOC_AMD_MACH`.

## Integration Points
SOF ACP ACPI machine selection creates a platform device whose ID matches one of `board_ids[]`. `acp-mach-common.c` consumes the selected `acp_card_drvdata` and builds links against SOF CPU components such as `acp-sof-sp`, `acp-sof-hs`, `acp-sof-bt`, and `acp-sof-dmic`.

## Risks
The static board data is mutable because probe writes `tdm_mode` and `acp_rev` into the shared template. Multiple devices with the same ID could share state unexpectedly. A mismatch between platform ID strings and ACPI `.drv_name` values prevents binding.

## Test/Build Signals
Build requires the common machine namespace import. Runtime signals include platform ID match, successful DAI-link creation, expected SOF backend links for the chosen codec combination, card registration, and no `Failed to create DAI links` errors.
