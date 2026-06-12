# Research: sources/linux/sound/pci/au88x0/au88x0_eqdata.c

## Purpose
`au88x0_eqdata.c` provides static coefficient, gain, state, and level tables for the Vortex hardware EQ. It is included directly into `au88x0_eq.c` and supplies the normal ten-band EQ configuration plus reset and pipe defaults.

## Important APIs/Data Structures
Important constants include `asEqCoefsZeros`, `asEqCoefsPipes`, `asEqCoefsNormal`, `eq_gains_normal`, `eq_gains_zero`, `eq_gains_current`, `eq_states_zero`, `asEqOutStateZeros`, and `eq_levels`. `asEqCoefsNormal` is an `auxxEqCoeffSet_t` with left/right biquad coefficient sets and default gains.

## Control Flow
There is no executable control flow. `vortex_EqHw_ZeroState` uses the zero coefficient, zero gain, zero state, and level arrays. `vortex_EqHw_ProgramPipe` uses pipe coefficients and current gains for bypass-like operation. `vortex_Eqlzr_ReadAndSetActiveCoefSet` copies `asEqCoefsNormal` and applies `eq_gains_normal`.

## Dependencies
The file depends on `auxxEqCoeffSet_t` and `u16` declarations from `au88x0_eq.h` and the surrounding include environment. Because it is included as C source, all declarations are `static const`.

## Integration Points
These tables define the default audible EQ profile exposed by `au88x0_eq.c` controls and the hardware reset state used during initialization and shutdown. They must match the ten-band control labels and the EQ hardware write loops.

## Risks
The coefficient values are opaque hardware constants. `asEqCoefsPipes` and other support arrays include extra entries beyond the active ten-band count, so future refactors must preserve expected indexing. Direct inclusion means symbols must remain internal to avoid duplicate definitions.

## Test/Build Signals
Build signals include no array initializer or type mismatch warnings. Runtime signals include a clean EQ initialization path, neutral default band gains, valid peak readings, and no audible corruption when switching between normal EQ and pipe/bypass programming.
