# Research: sources/linux/sound/soc/renesas/rcar/ctu.c

## Purpose
`ctu.c` implements the Channel Count Conversion Unit. It exposes mixer controls for channel pass-through and four scale-value matrix rows, programs CTU coefficients, and integrates CTU into the CMD-routed SCU processing chain.

## Important APIs/Data Structures
- `struct rsnd_ctu` stores the CTU module, pass controls, four `SV` coefficient controls, reset control, channel state, and flags.
- `rsnd_ctu_probe()` discovers CTU child nodes, gets `ctu.N` clocks, and initializes `RSND_MOD_CTU` modules.
- `rsnd_ctu_pcm_new()` registers `CTU Pass`, `CTU SV0` through `CTU SV3`, and `CTU Reset` ALSA controls.
- `rsnd_ctu_init()` powers the block, resets it, and writes CTU values.
- `rsnd_ctu_id()` and `rsnd_ctu_id_sub()` map raw CTU ids to block/subslot ids.

## Control Flow
Probe counts available CTU nodes, allocates state, maps child index to clock name `ctu.<i / 4>`, and initializes each module. CTU `.probe` attaches a matching CMD module. On pcm_new, controls are registered once per CTU. Runtime init powers the clock, toggles software reset, writes `CTU_ADINR`, builds `CTU_CPMDR` from pass settings, computes `CTU_SCMDR`, writes selected `CTU_SVxxR` coefficient rows, and exits initialization mode. Quit halts CTU and powers the module off.

## Dependencies
CTU depends on CMD routing, core kcontrol helpers, runtime channel helpers, module power helpers, and SCU register mappings. Device-tree child nodes and `ctu.N` clocks determine availability.

## Integration Points
DAI parsing connects CTU nodes through `rsnd_parse_connect_ctu`. Core calls its module ops in the stream lifecycle. DVC and MIX use `rsnd_runtime_channel_after_ctu()` to account for CTU-converted channel counts. Debugfs can dump each CTU register window.

## Risks
CTU settings are entirely user-control driven and not validated against all topology constraints. The code logs an error when CTU and TDM split are both involved but still returns the converted channel if present. Clock name sharing by `i / 4` assumes the raw CTU node layout matches hardware grouping. Reset control can clear all user coefficients when the reset kcontrol is set.

## Test/Build Signals
Build should confirm all CTU register aliases and kcontrol helpers are available. Runtime tests should verify control creation, coefficient writes, reset behavior, CTU plus DVC/MIX routing via CMD, and channel conversion effects on downstream modules. Debugfs register dumps should show `CPMDR`, `SCMDR`, and `SVxxR` updates after mixer control changes.
