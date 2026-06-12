# Research: sources/linux/sound/pci/au88x0/au88x0_eq.c

## Purpose
`au88x0_eq.c` implements the hardware equalizer for AU8810/AU8830-class Vortex chips. It programs EQ coefficients, gains, levels, bypass paths, and ALSA mixer controls for enabling EQ, adjusting ten stereo bands, and reading peak levels.

## Important APIs/Data Structures
The file uses `eqlzr_t`, `eqhw_t`, and `auxxEqCoeffSet_t` from `au88x0_eq.h`. Hardware helpers include `vortex_EqHw_SetLeftCoefs`, `vortex_EqHw_SetRightCoefs`, `vortex_EqHw_SetLeftGainsTarget`, `vortex_EqHw_SetLevels`, `vortex_EqHw_Enable`, and `vortex_EqHw_Disable`. Higher-level helpers include `vortex_Eqlzr_init`, `vortex_Eqlzr_SetBypass`, `vortex_Eqlzr_SetAllBands`, and `vortex_Eqlzr_GetAllPeaks`. ALSA controls are created by `vortex_eq_init`.

## Control Flow
Initialization zeros the EQ state, sets sample rate `0x11`, copies the normal coefficient set, loads normal gains, programs ten-band filters, configures bypass/A3D bypass gain, and enables the hardware block. ALSA band control `put` callbacks update cached left/right gains and write target gain registers unless hardware access is bypassed. The enable control flips `this54` and reprograms bypass versus active gains. Shutdown clears A3D EQ IO, programs pipe coefficients, and disables the block.

## Dependencies
The file includes `au88x0.h`, `au88x0_eq.h`, and `au88x0_eqdata.c`. It depends on `hwwrite` and `hwread`, ALSA control APIs, and `vortex_t->eq`.

## Integration Points
`vortex_core_init` calls `vortex_eq_init`, and codec playback routing in `vortex_connect_codecplay` routes front playback through EQ inputs/outputs on non-AU8820 builds. `vortex_core_shutdown` calls `vortex_eq_free`.

## Risks
Field names such as `this10` and `this54` are reverse-engineered placeholders. `vortex_eq_free` does not remove ALSA controls because a commented block notes prior crashes. Some arrays are larger than the active ten-band count, and sign inversion depends on `eqhw->this08`. `snd_vortex_peaks_get` returns `-1` rather than a conventional errno on peak-count mismatch.

## Test/Build Signals
Build coverage should include non-AU8820 variants. Runtime signals include visible `EQ Enable`, ten band volume controls, and volatile `EQ Peaks`; toggling EQ should change bypass programming without losing audio; band writes should update hardware when EQ is active; shutdown should not crash despite retained control objects.
