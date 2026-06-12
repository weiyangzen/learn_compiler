# Research: sources/linux/sound/soc/sof/amd/rembrandt.c

## Purpose
Defines Rembrandt ACP DAI capabilities and initializes the Rembrandt SOF DSP ops table.

## Important APIs/Data Structures
`rembrandt_sof_dai[]` declares HS, BT, SP, DMIC, and HS virtual DAI entries. `sof_rembrandt_ops` is exported and filled by `sof_rembrandt_ops_init()`.

## Control Flow
Ops init copies `sof_acp_common_ops` and installs the Rembrandt DAI table. Runtime callbacks remain common ACP callbacks.

## Dependencies
Depends on ASoC DAI structures, SOF ops, and AMD ACP common ops.

## Integration Points
Referenced by `pci-rmb.c` in its Rembrandt `sof_dev_desc`.

## Risks
Topology compatibility depends on DAI names and IDs. Playback supports up to eight channels, while I2S capture is stereo-only and DMIC capture supports two to four channels.

## Test/Build Signals
Built into `snd-sof-amd-rembrandt`; successful probe registers the declared DAIs with the SOF component.
