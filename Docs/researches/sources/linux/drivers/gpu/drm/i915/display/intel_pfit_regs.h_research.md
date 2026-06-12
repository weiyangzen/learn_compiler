# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pfit_regs.h

## Purpose
This header defines panel fitter MMIO registers and bitfields for legacy GMCH and CPU/PCH panel fitter blocks.

## Important APIs/Data Structures
Macros define `PFIT_CONTROL`, `PFIT_PGM_RATIOS`, `PFIT_AUTO_RATIOS`, CPU fitter registers `PF_CTL`, `PF_WIN_SZ`, `PF_WIN_POS`, `PF_VSCALE`, and `PF_HSCALE`, and fields for enable bits, pipe selection, scaling modes, filters, interpolation, dithering, window size/position, and scaling masks.

## Control Flow
There is no control flow. Consumers compose register values using these macros and read fields with `REG_FIELD_GET()`.

## Dependencies
The header depends on `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.

## Integration Points
`intel_pfit.c` uses these definitions to program and read panel fitter state. `intel_overlay.c` reads pfit ratios/control to adjust overlay scaling when a legacy panel fitter is active.

## Risks
Register definitions span multiple hardware generations with different bit meanings. Misusing 965+ masks on pre-965 fields, or CPU fitter fields on GMCH registers, would corrupt display scaling state.

## Test/Build Signals
Build signals are macro expansion and type compatibility in pfit/overlay code. Runtime signals are indirect through pfit programming/readout behavior and display scaling correctness.
