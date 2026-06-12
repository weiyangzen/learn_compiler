# Research: sources/linux/sound/pci/ctxfi/ctmixer.c

## Purpose
This file implements ctxfi ALSA mixer controls and internal mixer topology. It allocates SUM and AMIXER resources, wires playback/capture paths, creates ALSA kcontrols, and maps user controls to hardware mixer operations.

## Important APIs and Data Structures
Internal enums `CT_SUM_CTL`, `CT_AMIXER_CTL`, and `CTALSA_MIXER_CTL` index SUM resources, AMIXER resources, and ALSA controls. `ct_kcontrol_init_table` describes exposed control names. Public functions are `ct_mixer_create()`, `ct_mixer_destroy()`, and `ct_alsa_mix_create()`. `struct ct_mixer` is declared in `ctmixer.h` and stores the ATC pointer, resource arrays, switch bitmap, and port routing callbacks.

## Control Flow
`ct_mixer_create()` allocates arrays, gets SUM/AMIXER resources from ATC resource managers, installs callback methods, and builds topology. `ct_mixer_topology_build()` wires master, wave, S/PDIF, PCM-in, line-in, mic-in, and capture mixers by calling AMIXER `setup()` operations. `ct_alsa_mix_create()` calls `ct_mixer_kcontrols_create()`, which creates volume, switch, IEC958, and model-dependent controls. Control put callbacks update AMIXER scales, recording selections, hardware unmute paths, IEC958 status, output switch state, or mic source state.

## Dependencies
The file depends on `ctmixer.h`, `ctamixer.h`, ALSA control/PCM/TLV APIs, and resource managers for SUM and AMIXER. It calls ATC methods for hardware capabilities, mute/unmute operations, IEC958 state, output switch, mic source switch, and card mixer naming.

## Integration Points
The ATC object owns `atc->mixer`, passes resource managers through `atc->rsc_mgrs`, and exposes the mixer to PCM routing code through `get_output_ports`, `set_input_left`, and `set_input_right`. `cthw20k2.c` provides hardware capabilities that influence which controls are created.

## Risks
The file contains a static `kctls[2]` cache with a comment noting multi-card risk. Resource allocation failure paths must release partially allocated SUM/AMIXER resources correctly. ALSA control state and hardware mixer state can diverge if commit operations fail. Switch operations touch shared routing and hardware mute state, so ordering matters for capture source selection.

## Test and Build Signals
Build signals include successful compilation with ALSA control APIs and ctxfi resource types. Runtime signals include visible mixer controls in ALSA, correct default mute states, working playback/capture volume changes, IEC958 controls, and successful suspend/resume restoration when enabled.
