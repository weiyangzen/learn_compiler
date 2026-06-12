# Research: sources/linux/sound/pci/au88x0/au88x0_eq.h

## Purpose
`au88x0_eq.h` declares the equalizer coefficient and runtime state structures used by `au88x0_eq.c`. It captures the reverse-engineered layout for EQ hardware programming and cached ALSA control state.

## Important APIs/Data Structures
`auxxEqCoeffSet_t` contains 50 left coefficients, 50 right coefficients, and ten gains per side. `eqhw_t` stores the active filter count and a flag used by coefficient/gain sign handling. `eqlzr_t` embeds `eqhw_t`, bypass gain fields, band count, disabled/active flags, A3D bypass factors, the active coefficient set, and `this130`, the 20-entry left/right gain cache.

## Control Flow
The header has no executable flow. `vortex_Eqlzr_init` initializes these fields, `vortex_Eqlzr_SetLeftGain` and `vortex_Eqlzr_SetRightGain` update `this130`, and EQ hardware helpers read `this04.this04` to determine how many biquad bands to program.

## Dependencies
The header depends on kernel integer typedefs such as `u16` and `s32` from the surrounding driver include environment. It is directly included by `au88x0_eq.c`.

## Integration Points
`vortex_t` embeds an `eqlzr_t`, so this header defines the persistent state shared between EQ hardware programming and ALSA mixer callbacks. The shape of `auxxEqCoeffSet_t` must match the static coefficient tables in `au88x0_eqdata.c`.

## Risks
The structure field names are reverse-engineered placeholders, which increases maintenance risk. The comments speculate about several meanings, including stereo and codec flags. Any change to band count must update coefficient/gain table sizes, ALSA control counts, and hardware write loops together.

## Test/Build Signals
Build validation is successful compilation of `au88x0_eq.c` with matching table initializers. Runtime validation is indirect: EQ controls should read/write the `this130` cache correctly, and hardware helpers should program exactly ten bands per side without indexing outside coefficient arrays.
