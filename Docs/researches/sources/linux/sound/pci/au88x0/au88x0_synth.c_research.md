# Research: sources/linux/sound/pci/au88x0/au88x0_synth.c

## Purpose
`au88x0_synth.c` programs the Vortex wavetable (WT) engine and WT DMA routing. The comments state the WT path is intended for a wavetable synthesizer but is not fully working.

## Important APIs/Data Structures
The file uses WT register macros and `wt_voice_t` from `au88x0_wt.h`. Key helpers are `vortex_wt_setstereo`, `vortex_wt_setdsout`, `vortex_wt_allocroute`, `vortex_wt_connect`, `vortex_wt_SetReg`, and `vortex_wt_init`. It also references FIFO, ADB, and mixer connection helpers implemented in `au88x0_core.c`.

## Control Flow
`vortex_wt_init` initializes each WT bank's DS, control, ramp, and sample-ramp registers, then clears per-voice parameter and delay registers before enabling the bank control bit. `vortex_wt_connect` allocates mixer inputs for WT output routes, routes WT outputs to those mixins, connects mixins to playback mixers, and sets every WT voice run bit. `vortex_wt_allocroute` configures a single WT voice/FIFO for active channel count, sets stereo and mixdown mode, writes default parameter and delay registers, and caches voice parameter values.

## Dependencies
The file depends on `au88x0.h`, `au88x0_wt.h`, `hwwrite`, `hwread`, `vortex_adb_checkinout`, `vortex_route`, `vortex_connection_mixin_mix`, and WT FIFO helpers from the core. WT code is excluded for AU8810 in surrounding call sites.

## Integration Points
`vortex_core_init` calls `vortex_wt_init` for non-AU8810 builds. `vortex_connect_default` calls `vortex_wt_connect`. `au88x0_pcm.c` uses `vortex_wt_allocroute` and WT DMA helpers for `VORTEX_PCM_WT` streams.

## Risks
The file contains explicit FIXME comments for WT audio routing and rate/volume calculations. Several useful register access routines are disabled under `#if 0`. Parameter values are partly guessed or logged for debugging. Since WT DMA is noted as stuck, runtime use can fail even when build and route setup succeed.

## Test/Build Signals
Build validation requires non-AU8810 variants. Runtime signals include WT PCM creation, no out-of-range warnings from `vortex_wt_SetReg`, valid WT FIFO state transitions, audible WT playback if hardware support works, and no period-callback crashes when the known WT delta issue appears.
