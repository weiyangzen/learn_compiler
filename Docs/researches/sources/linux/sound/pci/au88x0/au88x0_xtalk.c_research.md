# Research: sources/linux/sound/pci/au88x0/au88x0_xtalk.c

## Purpose
`au88x0_xtalk.c` programs the Vortex crosstalk cancellation block used by A3D rendering. It contains coefficient, gain, delay-line, and state tables for pipe, wide, narrow, and diamond profiles, plus MMIO helpers that load those profiles into the hardware.

## Important APIs/Data Structures
The file uses `xtalk_gains_t`, `xtalk_dline_t`, `xtalk_instate_t`, `xtalk_state_t`, and `xtalk_coefs_t` from `au88x0_xtalk.h`. Important helpers include `vortex_XtalkHw_SetLeftEQ`, `vortex_XtalkHw_SetRightEQ`, `vortex_XtalkHw_SetLeftXT`, `vortex_XtalkHw_SetRightXT`, `vortex_XtalkHw_SetGains`, `vortex_XtalkHw_SetDelay`, `vortex_XtalkHw_SetSampleRate`, `vortex_XtalkHw_Enable`, and `vortex_XtalkHw_Disable`.

## Control Flow
`vortex_XtalkHw_init` calls `vortex_XtalkHw_ZeroState`, which clears IO, coefficients, gains, delay lines, and filter states. Profile programming functions load EQ and crossfeed coefficients plus delay settings: `ProgramPipe` removes crossfeed, `ProgramXtalkWide` and `ProgramXtalkNarrow` select speaker-like profiles, and `ProgramDiamondXtalk` selects the diamond profile. A3D initialization chooses one profile, sets gains for all A3D channels, sets sample rate, and enables the block.

## Dependencies
The file includes `au88x0_xtalk.h`, which includes `au88x0.h`. It depends on Vortex MMIO helpers and static access from `au88x0_a3d.c` through the header declarations.

## Integration Points
`au88x0_a3d.c` calls x-talk initialization and profile programming from `Vort3DRend_Initialize`, then routes A3D slice outputs into x-talk inputs and x-talk outputs to playback mixers.

## Risks
Many right-channel crossfeed constants are declared `__maybe_unused`; programming functions often reuse left XT coefficients for right XT. Register offsets and coefficient values are opaque. There are no ALSA controls in this file to change profiles at runtime. Any profile error affects all A3D playback because x-talk is shared.

## Test/Build Signals
Build signals include successful non-AU8820 compilation with A3D. Runtime signals include clean A3D initialization, audible stereo output after `ProgramPipe`, profile changes that do not mute output, valid sample-rate programming, and no x-talk-related route warnings from A3D connection.
