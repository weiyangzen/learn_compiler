# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pfit.h

## Purpose
This header declares the Intel panel fitter compute, mode-valid, enable/disable, and hardware readout interfaces.

## Important APIs/Data Structures
It declares `intel_pfit_compute_config()`, `intel_pfit_mode_valid()`, ILK/PCH pfit enable/disable/get_config helpers, and i9xx/GMCH pfit enable/disable/get_config helpers. It forward declares DRM mode/connector state and Intel CRTC/display state structures.

## Control Flow
No runtime flow exists. The header provides a stable interface between connector atomic-check logic, modeset programming, and hardware readout.

## Dependencies
The header relies on opaque structures and enum forward declarations, including `enum intel_output_format`.

## Integration Points
Display modeset code calls these APIs for pfit setup across platform generations. Mode validation delegates to scaler constraints through the implementation.

## Risks
Callers must select enable/disable helpers matching platform generation and the state fields populated by compute/readout. Calling ILK helpers on GMCH state, or vice versa, would use the wrong registers.

## Test/Build Signals
Build signals are prototype consistency across platform modeset code. Runtime validation is in `intel_pfit.c`.
