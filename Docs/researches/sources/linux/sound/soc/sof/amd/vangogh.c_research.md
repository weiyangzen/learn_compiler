# Research: sources/linux/sound/soc/sof/amd/vangogh.c

## Purpose
Defines Vangogh ACP DAI capabilities and Vangogh-specific SOF ops adjustments, including DMI-driven signed firmware and post-boot delay quirks.

## Important APIs/Data Structures
`vangogh_sof_dai[]` declares HS, BT, SP, DMIC, and HS virtual DAIs. `sof_vangogh_ops` is exported. `sof_vangogh_post_fw_run_delay()` delays host-to-DSP traffic after resume when selected by quirks.

## Control Flow
Ops init copies common ACP ops, assigns DAI table/count, then checks `acp_sof_quirk_table`. Signed firmware quirks replace `.load_firmware`; post-run-delay quirks install `.post_fw_run`.

## Dependencies
Depends on DMI matching, ACP common ops, signed firmware loader from `acp-loader.c`, and ASoC DAI definitions.

## Integration Points
Used by `pci-vangogh.c`; the Steam Deck OLED style DMI quirk is declared in `acp.c`.

## Risks
Quirk behavior is global to the exported ops instance and depends on DMI detection during init. Delay only applies after first boot.

## Test/Build Signals
Built into `snd-sof-amd-vangogh`; signed firmware systems should request `sof-vangogh-code.bin` and `sof-vangogh-data.bin`.
