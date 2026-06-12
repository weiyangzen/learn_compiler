# Research: sources/linux/sound/pcmcia/vx/vxp_mixer.c

## Purpose
This file adds VXPocket-specific ALSA mixer controls for microphone input level or microphone boost. It bridges generic VX mixer control registration to the PCMCIA card-specific register functions in `vxp_ops.c`.

## Important APIs/Data Structures
- `vxp_add_mic_controls()` is the exported local entry used by `snd_vxpocket_ops.add_controls`.
- `vx_control_mic_level` exposes `Mic Capture Volume` for `VX_TYPE_VXPOCKET`, with integer range 0 to 8 and a TLV scale.
- `vx_control_mic_boost` exposes boolean `Mic Boost` for `VX_TYPE_VXP440`.
- `struct snd_vxpocket::mic_level` caches either the linear mic level or boost flag.

## Control Flow
During control setup, `vxp_add_mic_controls()` mutes the input path by setting mic level or boost to zero, then registers the control appropriate to the hardware type. Put callbacks validate input, take `_chip->mixer_mutex`, call `vx_set_mic_level()` or `vx_set_mic_boost()`, update `mic_level`, and report whether the control value changed.

## Dependencies
The file depends on ALSA control/TLV APIs, `struct vx_core`, `struct snd_vxpocket`, `to_vxpocket()`, and the low-level setters declared in `vxpocket.h` and implemented in `vxp_ops.c`.

## Integration Points
`vxp_ops.c` wires `vxp_add_mic_controls()` into `snd_vxpocket_ops`; the generic VX core invokes it while setting up card controls after firmware and hardware initialization. Audio-source switching in `vxp_ops.c` later uses `mic_level` to restore the selected microphone level when the mic input is chosen.

## Risks
The meaning of `mic_level` differs by card type, so code shared between VXPocket and VXP440 must always branch on `_chip->type`. Hardware writes are skipped if the card is stale, but ALSA cached control state can still update, so disconnect behavior should be checked carefully.

## Test/Build Signals
Build success requires VXPocket and generic VX core support. Runtime signals include presence of `Mic Capture Volume` on VXPocket, presence of `Mic Boost` on VXPocket440, valid range enforcement, and audible/input-level changes when switching line, mic, and digital sources.
