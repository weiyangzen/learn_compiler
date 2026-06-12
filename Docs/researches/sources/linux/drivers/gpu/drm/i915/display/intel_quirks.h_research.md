# Research: sources/linux/drivers/gpu/drm/i915/display/intel_quirks.h

## Purpose

`intel_quirks.h` defines display quirk identifiers and declares the quirk initialization/query API used by i915 display code.

## Important APIs/data structures

- `enum intel_quirk_id` enumerates quirks for backlight presence, DDI disabled time, T12 delay, inverted brightness, LVDS SSC disable, PPS backlight power hook suppression, fast-wake sync length, eDP HBR2 link-rate limiting, and Panel Replay disablement.
- `intel_init_quirks()` initializes global display quirks from PCI/DMI matching.
- `intel_init_dpcd_quirks()` initializes DP sink-specific quirks from PCI and DPCD identity matching.
- `intel_has_quirk()` and `intel_has_dpcd_quirk()` query global and per-DP quirk masks.

## Control flow

The header has no runtime control flow. It exposes the quirk contract to callers while leaving match tables and hook functions private to `intel_quirks.c`.

## Dependencies

- Includes `<linux/types.h>` for `bool`.
- Forward-declares `struct intel_display`, `struct intel_dp`, and `struct drm_dp_dpcd_ident`.

## Integration points

- Display initialization includes this header to seed quirk masks.
- Feature-specific code includes it to test whether a quirk should alter behavior.
- DP probing uses the DPCD identity declaration to apply sink-specific quirks.

## Risks

- Adding enum values changes the mask namespace; callers and persistence assumptions must remain aligned.
- Global and DPCD quirks share one enum, so call sites must query the correct mask.

## Test/build signals

- Compile all users after adding or renaming a quirk ID.
- Runtime validation should confirm matching systems set exactly the intended bits and feature code responds to the correct query helper.
