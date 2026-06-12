# Research: sources/linux/sound/ppc/burgundy.c

## Purpose
This file implements mixer and automute support for PowerMac Burgundy audio codecs. It provides byte/word register access helpers, creates ALSA controls for volumes, gains, switches, and initializes model-specific Burgundy defaults.

## Important APIs/Data Structures
- `snd_pmac_burgundy_init()` is the exported codec initialization entry.
- `snd_pmac_burgundy_wcw()/rcw()` access 32-bit Burgundy codec words through AWACS codec control/status cycles.
- `snd_pmac_burgundy_wcb()/rcb()` access byte registers.
- `BURGUNDY_VOLUME_W`, `BURGUNDY_VOLUME_2B`, `BURGUNDY_VOLUME_B`, `BURGUNDY_SWITCH_W`, and `BURGUNDY_SWITCH_B` macros define ALSA mixer controls.
- Mixer arrays split common controls from iMac and PowerMac-specific controls.

## Control Flow
Initialization first checks for disabled hardware, writes default output enables, source selects, gains, attenuation, and volume registers, chooses headphone-detect masks based on iMac versus other machines, then registers common and model-specific mixer controls. It stores switch controls on `struct snd_pmac` for automute notifications and installs automute callbacks. Control callbacks translate ALSA values to Burgundy register encodings, including the volume offset, inverted attenuation, stereo packing, and bit masks.

## Dependencies
The file depends on `pmac.h`, Burgundy register constants from `burgundy.h`, AWACS register masks from `awacs.h`, Open Firmware compatibility checks, ALSA control APIs, and common PMAC automute support.

## Integration Points
`powermac.c` calls `snd_pmac_burgundy_init()` when `snd_pmac_detect()` selected `PMAC_BURGUNDY`. `pmac.c` later invokes `update_automute` on control-port IRQs. The codec access path uses the AWACS MMIO region stored in `chip->awacs`.

## Risks
Burgundy register communication uses short polling loops and debug prints on timeout, so marginal hardware can produce partially applied mixer updates. Control private values pack addresses, offsets, masks, stereo flags, and attenuation flags; incorrect packing affects unrelated bits. In `snd_pmac_burgundy_init()`, `chip->master_sw_ctl` is overwritten for line/headphone switch additions, which is relevant for automute notification behavior.

## Test/Build Signals
Build requires the composite `snd-powermac` module. Runtime signals include mixer name `PowerMac Burgundy`, correct iMac versus PowerMac control set, working master/speaker/line/headphone switches, successful default register programming, headphone automute changes, and no disabled-by-MacOS warning unless hardware is actually unavailable.
