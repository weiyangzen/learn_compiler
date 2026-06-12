# Research: sources/linux/sound/pci/au88x0/au88x0_xtalk.h

## Purpose
`au88x0_xtalk.h` declares the data types, mode constants, and static function prototypes for the Vortex crosstalk cancellation hardware support.

## Important APIs/Data Structures
The header defines `XTDLINE_SZ`, `XTGAINS_SZ`, and `XTINST_SZ`, plus mode constants `XT_HEADPHONE`, `XT_SPEAKER0`, `XT_SPEAKER1`, and `XT_DIAMOND`. It aliases arrays for delay lines, gains, input state, coefficients, and output state. It declares static x-talk functions used by the including build unit, including gain programming, profile programming, sample-rate programming, enable/disable, and initialization.

## Control Flow
There is no executable control flow. The mode constants guide `Vort3DRend_Initialize` in `au88x0_a3d.c`, and the function prototypes allow that file to call helpers defined in `au88x0_xtalk.c` when the driver is assembled as a combined source unit.

## Dependencies
The header includes `au88x0.h` for `vortex_t` and integer types. Because prototypes are `static`, this header is intended for same-translation-unit inclusion patterns rather than a separately linked API.

## Integration Points
The A3D renderer depends on this header for profile selection and x-talk helper declarations. The declared helpers program the shared hardware block that receives A3D slice outputs and feeds playback mixers.

## Risks
There is a duplicate prototype for `vortex_XtalkHw_ProgramPipe`. Static declarations in a header are unusual and require the source inclusion/build order to match expectations. The interface exposes only low-level profile functions, with no validation for mode or chip capability.

## Test/Build Signals
Build validation is successful compilation of `au88x0_a3d.c` and `au88x0_xtalk.c` together without unused-static failures that matter to the build. Runtime validation is indirect through A3D initialization and audible output after x-talk enable.
