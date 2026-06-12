# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lvds.h

## Purpose
Declares LVDS helper APIs and provides stubs when i915-specific implementation is not built.

## Important APIs and Data Structures
Exports `intel_lvds_port_enabled()`, `intel_lvds_init()`, `intel_get_lvds_encoder()`, and `intel_is_dual_link_lvds()` under `I915`, with no-op or false/null stubs otherwise. It forward-declares `enum pipe`, `struct intel_display`, and uses `i915_reg_t`.

## Control Flow
Display initialization calls `intel_lvds_init()`. Hardware state readout can call `intel_lvds_port_enabled()`, and shared code can query the LVDS encoder or dual-link status.

## Dependencies
Includes Linux types and `i915_reg_defs.h`; implementation depends on panel, DMI, EDID, and display register helpers.

## Integration Points
Used by display initialization and legacy panel support without forcing LVDS code into non-I915 builds.

## Risks
Stubbed non-I915 behavior always reports no LVDS, so callers must not treat false/null as an error in those builds.

## Test and Build Signals
Build both `I915` and non-`I915` configurations and run LVDS detection/readout tests where implementation is present.
