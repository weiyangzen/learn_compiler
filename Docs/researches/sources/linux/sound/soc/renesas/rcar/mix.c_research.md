# Research: sources/linux/sound/soc/renesas/rcar/mix.c

## Purpose
`mix.c` implements the SCU mixer block. It maps specific SRC inputs to MIX volume registers, exposes playback volume and ramp controls, and programs mixer volume/ramp state for streams that combine multiple SRC/CTU paths.

## Important APIs/Data Structures
- `struct rsnd_mix` stores the module plus four single-value volume controls, ramp enable/up/down controls, and flags tracking initialized controls and active volume lanes.
- `rsnd_mix_probe()` discovers MIX nodes, gets `mix.N` clocks, and initializes modules.
- `rsnd_mix_pcm_new()` maps the connected SRC id to volume A/B/C/D and registers controls.
- `rsnd_mix_init()` powers on, resets, initializes, and applies volume settings.
- `rsnd_mix_ops` provides probe/init/quit/pcm_new/status/debug callbacks.

## Control Flow
Probe creates one MIX module per child node. The MIX `.probe` attaches a matching CMD module. During pcm_new, the connected SRC id selects `MDBAR`, `MDBBR`, `MDBCR`, or `MDBDR`; a `MIX Playback Volume` control is created for that lane and defaulted to full scale. Shared ramp controls are created once per MIX. Runtime init powers on, toggles reset, writes channel information, ramp settings, and inverted dB volume values, then updates dB settings through `MIX_MDBER`.

## Dependencies
MIX depends on CMD, core kcontrol helpers, SRC connection metadata, runtime channel-after-CTU helpers, SCU register mappings, and the shared `volume_ramp_rate` table.

## Integration Points
DAI parsing connects MIX nodes via `rsnd_parse_connect_mix`. CMD init later scans all DAIs sharing a MIX to build the route selection. DVC often follows MIX in the stream. Debugfs can dump MIX register windows.

## Risks
Only known SRC ids map to volume lanes; unknown SRC topology returns `-EINVAL`. Multiple streams sharing one MIX reuse shared ramp controls and separate lane controls, so control lifetime and duplicate registration depend on core kcontrol checks. Volume values are inverted before writing hardware registers, making user-visible full scale map to zero attenuation.

## Test/Build Signals
Build should validate MIX register aliases and ramp table bounds. Runtime tests should cover SRC ids 0, 1, 2, 3, 4, 5, 6, and 9 feeding a MIX, multiple DAIs sharing one MIX, ramp control updates, full-scale defaults, and debugfs visibility of `MIX_MDB*`, `MIX_MVPDR`, and `MIX_MDBER`.
