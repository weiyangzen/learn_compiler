# Research: sources/linux/sound/soc/sof/amd/renoir.c

## Purpose
Defines Renoir ACP DAI capabilities and initializes the Renoir SOF DSP ops table.

## Important APIs/Data Structures
`renoir_sof_dai[]` contains BT, SP, DMIC, and SP virtual DAI entries. `sof_renoir_ops` is exported and initialized by `sof_renoir_ops_init()`.

## Control Flow
Ops init copies AMD common ACP operations, then assigns Renoir DAI driver pointers and count.

## Dependencies
Depends on SOF ops, AMD ACP common ops, and ASoC DAI declarations.

## Integration Points
Used by `pci-rn.c` as the platform-specific ops for Renoir devices.

## Risks
Renoir lacks HS DAI entries present on newer platforms. Machine drivers and topology must use the Renoir DAI IDs/names exactly.

## Test/Build Signals
Built into `snd-sof-amd-renoir`. Runtime registration should expose four Renoir DAI entries.
