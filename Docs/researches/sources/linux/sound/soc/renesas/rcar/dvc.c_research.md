# Research: sources/linux/sound/soc/renesas/rcar/dvc.c

## Purpose
`dvc.c` implements Digital Volume Control and mute/ramp handling for playback and capture streams. It programs DVC volume, mute, zero-cross, and ramp registers and attaches the DVC path through CMD routing and DMA.

## Important APIs/Data Structures
- `struct rsnd_dvc` stores the DVC module and ALSA kcontrol backing storage for volume, mute, ramp enable, ramp up rate, and ramp down rate.
- `rsnd_dvc_probe()` discovers DVC child nodes, gets `dvc.N` clocks, and initializes modules.
- `rsnd_dvc_pcm_new()` registers playback/capture volume, mute, and ramp controls.
- `rsnd_dvc_init()` powers on, resets, initializes, and updates volume settings.
- `rsnd_dvc_dma_req()` requests DVC transmit DMA channels.

## Control Flow
Probe allocates one DVC per device-tree child and initializes module ops. The DVC `.probe` attaches a matching CMD module. On pcm_new, the driver creates direction-specific ALSA controls sized to the DAI channel count. Runtime init powers the block, toggles reset, writes `DVC_ADINR`, enables digital volume and zero-cross mute, sets ramp parameters when enabled, writes per-channel volume registers, and enables register access for updates. Quit halts and powers the block off.

## Dependencies
DVC depends on CMD, DMA, core kcontrol helpers, runtime channel helpers, ADINR/DALIGN utilities, and SCU register mappings. It uses the shared `volume_ramp_rate` table from `core.c`.

## Integration Points
DAI parsing connects DVC nodes via `rsnd_parse_connect_dvc`. CMD routing is attached from DVC probe. DMA may connect to the DVC module when the stream path requires memory-to-processing or processing-to-memory transfer. MIX and CTU can appear upstream before DVC.

## Risks
Ramp mode uses a scale-down FIXME for deriving ramp target values from digital volume, which can be imprecise. Control registration is per stream direction and channel count; topology changes can expose duplicate or mismatched controls if not handled by core duplicate checks. DVC assumes CMD/SRC path presence for many topologies, and DMA request direction is fixed to `"tx"`.

## Test/Build Signals
Build should verify DVC register aliases and ramp text bounds. Runtime validation should cover playback and capture controls, mute bit mapping, ramp enable/rate changes during active streams, CTU/MIX/DVC chains, DMA channel acquisition, and debugfs register dumps for `DVC_*` registers.
