# Research: sources/linux/sound/soc/sof/amd/acp63.c

## Purpose
Defines ACP6.3 platform DAIs and initializes the ACP6.3 SOF DSP ops table.

## Important APIs/Data Structures
`acp63_sof_dai[]` declares HS, BT, SP, DMIC, and HS virtual DAIs with playback/capture capabilities. `sof_acp63_ops` is the exported ops instance initialized by `sof_acp63_ops_init()`.

## Control Flow
Ops init copies `sof_acp_common_ops`, then assigns the ACP6.3 DAI array and count. Runtime behavior is inherited from the common ACP implementation.

## Dependencies
Depends on ASoC DAI structures, SOF ops, and AMD ACP common exports.

## Integration Points
Referenced by `pci-acp63.c` in its `sof_dev_desc` `.ops` and `.ops_init` fields.

## Risks
DAI names and IDs must match firmware topology and machine-driver expectations. Capture paths intentionally restrict I2S controllers to stereo while DMIC supports up to four channels.

## Test/Build Signals
Built into `snd-sof-amd-acp63`. Successful component registration should expose five ACP6.3 DAIs.
