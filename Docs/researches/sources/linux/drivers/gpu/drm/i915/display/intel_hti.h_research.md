# Research: sources/linux/drivers/gpu/drm/i915/display/intel_hti.h

## Purpose
Declares the small HTI resource reservation API.

## Important APIs and Data Structures
Forward-declares `struct intel_display` and `enum phy`, and exports `intel_hti_init()`, `intel_hti_uses_phy()`, and `intel_hti_dpll_mask()`.

## Control Flow
Consumers initialize HTI state early, then query whether a PHY or DPLL is unavailable to normal display ownership.

## Dependencies
Header-level dependency is Linux integer types; register and display internals are hidden in the implementation.

## Integration Points
Used by display bring-up paths that need to avoid HTI-reserved outputs or PLLs.

## Risks
Because it exposes `enum phy` only as a forward declaration, users must include the real enum definition before using concrete PHY values.

## Test and Build Signals
Compile coverage should include HTI users and platforms without HTI so the API remains harmless when the feature bit is absent.
