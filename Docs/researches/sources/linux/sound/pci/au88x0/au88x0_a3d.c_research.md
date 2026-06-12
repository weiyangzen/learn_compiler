# Research: sources/linux/sound/pci/au88x0/au88x0_a3d.c

## Purpose
`au88x0_a3d.c` implements the experimental A3D spatial processing support for the Aureal Vortex driver. It programs A3D source registers, initializes the crosstalk renderer, wires A3D outputs into the audio data bus, and exposes placeholder ALSA controls for HRTF, ITD, ILD/gain, and atmospheric filter parameters.

## Important APIs/Data Structures
The central object is `a3dsrc_t`, defined in `au88x0_a3d.h`, with `vortex`, `source`, `slice`, HRTF arrays, ITD delay line, gains, and filter state. Register helper routines include `a3dsrc_SetTimeConsts`, `a3dsrc_SetHrtfTarget`, `a3dsrc_SetItdTarget`, `a3dsrc_SetGainTarget`, and `a3dsrc_SetA3DControlReg`. Driver-level entry points are static but consumed through inclusion in the Vortex build unit: `vortex_Vort3D_enable`, `vortex_Vort3D_disable`, `vortex_Vort3D_connect`, and `vortex_Vort3D_InitializeSource`.

## Control Flow
Initialization calls `Vort3DRend_Initialize`, which initializes x-talk hardware, chooses a speaker/headphone/diamond profile, sets rate `0x11`, and enables x-talk. `vortex_A3dSourceHw_Initialize` binds each hardware source to a `vortex_t`, zeroes state, and sets the sample rate. `vortex_Vort3D_connect` allocates mixer inputs, routes A3D slice outputs to x-talk inputs, then routes x-talk outputs into playback mixers. Per-source enable uses `a3dsrc_ProgramPipe`, loads default time constants, and enables the slice.

## Dependencies
This file includes `au88x0_a3d.h`, the constant table file `au88x0_a3ddata.c`, `au88x0_xtalk.h`, and `au88x0.h`. It depends heavily on `hwwrite`, `hwread`, ADB route helpers, mixer helpers, resource allocation, and ALSA control APIs.

## Integration Points
`au88x0_core.c` initializes and tears down A3D through `vortex_Vort3D_enable` and `vortex_Vort3D_disable`, connects it in `vortex_connect_default`, and allocates an A3D source for `VORTEX_PCM_A3D` playback in `vortex_adb_allocroute`. ALSA controls are added to the card during A3D enable.

## Risks
Several coordinate translation functions are explicit `FIXME` stubs, so user controls do not compute real spatial coefficients. `vortex_a3d_unregister_controls` is empty. AU8810 routes are disabled because they are believed wrong. The code writes many magic registers derived from reverse engineering, so chip-variant mistakes can produce silence or unstable routing.

## Test/Build Signals
Build coverage requires a Vortex variant with A3D enabled, excluding AU8820 paths. Runtime signals include successful control registration, working `a3d` PCM route allocation, audible pass-through through A3D/x-talk, no resource exhaustion warnings, and no missing ALSA period callbacks for A3D playback.
