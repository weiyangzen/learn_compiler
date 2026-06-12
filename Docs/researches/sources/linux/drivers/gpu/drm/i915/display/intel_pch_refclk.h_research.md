# Research: sources/linux/drivers/gpu/drm/i915/display/intel_pch_refclk.h

## Purpose
This header declares PCH reference clock and LPT iCLKIP helpers used by display enable and initialization code.

## Important APIs/Data Structures
It forward declares `struct intel_crtc_state` and `struct intel_display`. Real APIs under `I915` include `lpt_program_iclkip()`, `lpt_disable_iclkip()`, `lpt_get_iclkip()`, `lpt_iclkip()`, `intel_init_pch_refclk()`, and `lpt_disable_clkout_dp()`. Non-I915 stubs return zero or do nothing.

## Control Flow
There is only compile-time conditional flow selecting real declarations or stubs.

## Dependencies
The header includes Linux types and avoids register/SBI dependencies. Those remain in `intel_pch_refclk.c`.

## Integration Points
PCH display code calls iCLKIP helpers for LPT PCH outputs, and initialization code calls `intel_init_pch_refclk()` after PCH type and encoders are known.

## Risks
Stubbed return of `0` for clock getters in non-I915 builds can mask accidental reliance on refclock programming outside supported builds.

## Test/Build Signals
Build both I915 and non-I915 configurations. Runtime behavior is signaled by the implementation's debug/error logs.
