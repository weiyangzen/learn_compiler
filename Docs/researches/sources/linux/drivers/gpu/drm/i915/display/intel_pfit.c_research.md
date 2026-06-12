# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pfit.c

## Purpose
This file computes, validates, programs, disables, and reads panel fitter state for GMCH and PCH-era Intel display platforms. It translates connector scaling modes into pipe/panel fitter windows or legacy GMCH pfit register state.

## Important APIs/Data Structures
Public APIs are `intel_pfit_compute_config()`, `intel_pfit_mode_valid()`, `ilk_pfit_enable()`, `ilk_pfit_disable()`, `ilk_pfit_get_config()`, `i9xx_pfit_enable()`, `i9xx_pfit_disable()`, and `i9xx_pfit_get_config()`. It uses `struct intel_crtc_state` fields `pipe_src`, `pch_pfit`, and `gmch_pfit`, plus DRM connector scaling modes and display modes.

## Control Flow
`intel_pfit_compute_config()` selects GMCH or PCH fitting. PCH fitting computes a destination rectangle for center/aspect/fullscreen/none scaling, marks pfit enabled, and on pre-SKL platforms validates centering, source size, scaling ratio, timing minimums, and no-cloning constraints. GMCH fitting modifies the adjusted CRTC timings for centered or aspect modes on older hardware, computes scaling ratios and border bits, rejects unsupported downscaling, and writes GMCH pfit state. Enable/disable functions program either CPU/PCH panel fitter window registers or legacy GMCH pfit registers, and readout reconstructs state from hardware.

## Dependencies
The implementation depends on DRM rectangle/mode helpers, Intel display register access, LVDS border registers, PCH/GMCH pfit registers, display platform/version flags, and SKL scaler mode validation.

## Integration Points
Connector atomic check paths call compute/valid functions before modeset programming. Platform modeset enable/disable paths call `ilk_*` or `i9xx_*` functions. Overlay code reads GMCH pfit state to adjust overlay destination coordinates.

## Risks
Panel fitting has many hardware-specific limits: centered PCH windows must satisfy strict formulas, interlaced windows need even vertical alignment, downscaling is restricted, cloning with pfit is rejected, and legacy GMCH fitting mutates adjusted timings. Incorrect readout can also misassign IVB/HSW fitters to pipes.

## Test/Build Signals
Runtime debug messages report invalid windows, oversize sources, scaling over limits, too-small timings, cloning rejection, and unsupported downscaling. Tests should cover center/aspect/fullscreen/none scaling on GMCH, ILK/PCH, IVB/HSW, and SKL+ scaler-backed paths.
