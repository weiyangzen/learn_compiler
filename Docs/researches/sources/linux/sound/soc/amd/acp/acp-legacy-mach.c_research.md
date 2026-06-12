# Research: sources/linux/sound/soc/amd/acp/acp-legacy-mach.c

## Purpose
This file implements the generic legacy AMD ACP machine-driver platform module for Chrome-style and related non-SOF ACP audio cards. It selects predefined card driver data based on platform device IDs and registers an ASoC card.

## Important APIs and Data Structures
- Static `struct acp_card_drvdata` instances describe supported codec combinations such as RT5682/RT1019, RT5682S/MAX, RT5682S/RT1019, ES83xx Renoir, NAU8825/MAX, Rembrandt variants, and DMIC-only cards.
- `acp_asoc_init_ops()` verifies and initializes machine-specific operations in the selected driver data.
- `acp_asoc_suspend_pre()` and `acp_asoc_resume_post()` call card-level operation hooks around suspend/resume.
- `acp_asoc_probe()` allocates card private data, selects DMI/platform data, initializes links, and registers the card.
- `board_ids[]` maps platform device names to the driver-data instances.

## Control Flow
The platform driver matches a board ID and obtains its `acp_card_drvdata`. Probe initializes operation hooks, allocates private card state, applies quirks or codec-specific setup, initializes DAI links through common machine helpers, assigns suspend/resume callbacks, and registers the ASoC card. System suspend and resume call through the card operations supplied by the common machine layer.

## Dependencies
The file depends on ASoC core, DAPM, PCM params, ACPI machine matching, DMI matching, `acp-mach.h`, and the ES83xx helper header. It imports symbols from the `SND_SOC_AMD_MACH` namespace.

## Integration Points
Platform devices created by ACP machine-selection code use names from `board_ids[]` to bind here. The driver delegates common DAI-link and codec-specific details to AMD machine-common code and ES83xx support while providing the platform-driver shell and selected card data.

## Risks
The correctness of each board ID depends on matching `acp_card_drvdata` fields to actual codec topology. Because many boards share one probe path, missing operation hooks or incorrectly initialized links can affect multiple products. Namespace imports must match provider modules or module loading fails.

## Test and Build Signals
Build requires `CONFIG_SND_SOC_AMD_LEGACY_MACH` and common machine support. Runtime signals include platform ID match, successful ASoC card registration for each board data variant, suspend/resume callbacks firing, and working codec routes for RT5682, RT1019, MAX98357A/MAX98360, NAU8825, ES83xx, and DMIC-only configurations.
