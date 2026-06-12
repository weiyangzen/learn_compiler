# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dp_aux_backlight.h

## Purpose
This header exposes the DP AUX backlight initialization hook to the rest of the i915 display code. It intentionally hides the Intel HDR and VESA callback implementations behind one connector-level setup function.

## Important APIs and Data Structures
The sole declared API is `intel_dp_aux_init_backlight_funcs(struct intel_connector *intel_connector)`. It forward-declares `struct intel_connector`, avoiding a heavy include dependency for callers.

## Control Flow
Callers include this header and invoke `intel_dp_aux_init_backlight_funcs()` during panel/backlight initialization. The implementation probes policy, VBT, Intel HDR capability, and VESA eDP capability before assigning `connector->panel.backlight.funcs`.

## Dependencies
The header has no include dependencies beyond its guard. The implementation depends on i915 connector, DP AUX, panel, and backlight internals, but those are deliberately not exposed here.

## Integration Points
This is the public boundary between generic i915 backlight setup and the DP AUX-specific implementation in `intel_dp_aux_backlight.c`. A zero return indicates AUX backlight functions were installed; negative errors allow callers to fall back to other backlight mechanisms.

## Risks
Because the interface is a single init function, all policy and capability distinctions are hidden from callers. Any change to initialization timing must ensure the connector has valid encoder, eDP DPCD, VBT, EDID/HDR metadata, and PWM fallback callbacks before this function is called.

## Test and Build Signals
Build failures would show missing `struct intel_connector` declarations or mismatched init prototypes. Runtime validation belongs to the C implementation: check that AUX backlight setup succeeds only on supported eDP panels and that non-AUX panels fall through cleanly.
