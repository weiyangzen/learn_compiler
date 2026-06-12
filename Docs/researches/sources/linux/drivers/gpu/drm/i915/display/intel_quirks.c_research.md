# Research: sources/linux/drivers/gpu/drm/i915/display/intel_quirks.c

## Purpose

`intel_quirks.c` applies known platform, subsystem, DMI, and sink-DPCD quirks to i915 display state. The quirks correct unreliable firmware or hardware behavior such as inverted backlight polarity, missing backlight declarations, LVDS SSC problems, timing delays, DDI disable timing, eDP link-rate limits, fast-wake sync length, and Panel Replay disablement for specific combinations.

## Important APIs/data structures

- Public functions: `intel_init_quirks()`, `intel_init_dpcd_quirks()`, `intel_has_quirk()`, and `intel_has_dpcd_quirk()`.
- `struct intel_quirk` matches PCI device, subsystem vendor, and subsystem device, then invokes a display hook.
- `struct intel_dpcd_quirk` additionally matches sink OUI and optional sink device ID before invoking a DP hook.
- `struct intel_dmi_quirk` holds DMI match tables for systems without meaningful PCI subsystem IDs.
- Quirk bits are stored in `display->quirks.mask` or `intel_dp->quirks.mask` using `enum intel_quirk_id` values from `intel_quirks.h`.

## Control flow

`intel_init_quirks()` iterates the PCI quirk table and applies hooks whose device/subsystem fields match the current PCI device, including wildcard support. It then iterates DMI quirk entries and applies hooks when `dmi_check_system()` matches. `intel_init_dpcd_quirks()` runs later when sink identity is available; it matches PCI fields plus sink OUI/device ID and applies DP-specific hooks. Query helpers test the relevant bitmask.

## Dependencies

- Linux DMI matching and PCI device fields.
- DRM logging helpers.
- i915 display core/type definitions for `struct intel_display`, `struct intel_dp`, and DP sink identity.
- `intel_quirks.h` for quirk IDs and public declarations.

## Integration points

- Display initialization calls `intel_init_quirks()` to set global display quirks before dependent subsystems query them.
- DP connector probing calls `intel_init_dpcd_quirks()` once DPCD identity is available.
- Backlight, LVDS, DDI, eDP link training, fast wake, and Panel Replay logic query `intel_has_quirk()` or `intel_has_dpcd_quirk()`.

## Risks

- Over-broad PCI or DMI matches can apply quirks to unrelated systems.
- Under-specified sink matching can disable features for panels that share an OUI but not the problematic behavior.
- The enum values drive bit positions; reordering without care can break assumptions for compiled code using the mask.

## Test/build signals

- Build coverage should catch table initializer/prototype drift.
- Runtime signals include `drm_info()` quirk application messages and corrected behavior on listed systems.
- Regression checks should verify non-matching systems do not receive the quirk bits.
