# Research: sources/linux/sound/pci/au88x0/au88x0_a3ddata.c

## Purpose
`au88x0_a3ddata.c` supplies static initializer tables and default constants for the A3D processing code. It is included directly by `au88x0_a3d.c`, not built as an independent translation unit.

## Important APIs/Data Structures
The key tables are `A3dHrirZeros`, `A3dHrirImpulse`, `A3dHrirOnes`, `A3dHrirSatTest`, `A3dHrirDImpulse`, and `A3dItdDlineZeros`. The active path primarily uses the zero and impulse tables to clear state and program identity-like pass-through HRTF behavior. Default time constants are `GainTCDefault`, `ItdTCDefault`, `HrtfTCDefault`, and `CoefTCDefault`.

## Control Flow
There is no control flow in this file. `au88x0_a3d.c` consumes the constants during `a3dsrc_ZeroState`, `a3dsrc_ProgramPipe`, and `vortex_Vort3D_InitializeSource`. Zero tables clear hardware state, while impulse tables make the HRTF stage behave like a simple pass-through.

## Dependencies
The file depends on typedefs from `au88x0_a3d.h`, especially `a3d_Hrtf_t` and `a3d_ItdDline_t`. It is intentionally coupled to the including file's scope, so the declarations are `static`.

## Integration Points
These constants feed the A3D register programming routines that write HRTF current/target and ITD delay-line registers. They also define the baseline behavior users hear before any spatial parameter controls attempt to alter a source.

## Risks
Several tables are marked `__maybe_unused`, reflecting incomplete or diagnostic code paths. If table lengths drift from `HRTF_SZ` or `DLINE_SZ`, initialization writes could be incomplete or overrun at compile time. Because the file is included as C source, adding non-static symbols would risk duplicate definitions.

## Test/Build Signals
Build validation is successful compilation through `au88x0_a3d.c` with no initializer-size warnings. Runtime signals are clean A3D reset, no stale HRTF/delay-line state, and audible pass-through when `A3dHrirImpulse` is loaded by `a3dsrc_ProgramPipe`.
