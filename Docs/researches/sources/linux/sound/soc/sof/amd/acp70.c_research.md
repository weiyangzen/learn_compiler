# Research: sources/linux/sound/soc/sof/amd/acp70.c

## Purpose
Defines ACP7.0/7.1 platform DAIs and initializes the ACP70 SOF DSP ops table.

## Important APIs/Data Structures
`acp70_sof_dai[]` contains HS, BT, SP, DMIC, and HS virtual DAI entries. `sof_acp70_ops` is exported and populated by `sof_acp70_ops_init()`.

## Control Flow
Initialization copies common AMD ACP ops and installs the ACP70 DAI driver table and count. All probe, IPC, firmware loading, PCM, trace, debug, and PM behavior is inherited.

## Dependencies
Depends on `sof_acp_common_ops`, ASoC DAI definitions, and SOF ops infrastructure.

## Integration Points
Used by `pci-acp70.c` for ACP70/ACP71/ACP72 PCI revisions.

## Risks
This file mirrors ACP6.3 capabilities; future hardware-specific DAI differences would require changing this table rather than only PCI descriptors.

## Test/Build Signals
Built into `snd-sof-amd-acp70`. Runtime component registration should expose the five declared DAI names.
