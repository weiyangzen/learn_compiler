# Research: sources/linux/drivers/gpu/drm/i915/display/intel_lvds.c

## Purpose
Implements legacy integrated LVDS panel support: detection, connector/encoder setup, panel power sequencing, mode computation, backlight integration, and dual-link determination.

## Important APIs and Data Structures
Exports `intel_lvds_port_enabled()`, `intel_lvds_init()`, `intel_get_lvds_encoder()`, and `intel_is_dual_link_lvds()`. Internal structures are `struct intel_lvds_pps` for panel power sequencing and `struct intel_lvds_encoder` for encoder state, LVDS register, dual-link flag, initial PPS/LVDS values, and attached connector.

## Control Flow
Initialization filters false-positive systems with DMI and VBT, chooses `LVDS` or `PCH_LVDS`, validates PCH detection/VBT presence, allocates connector and encoder, installs encoder hooks, reads initial PPS/LVDS state, discovers fixed panel mode via EDID, VBT, or current encoder mode, initializes panel/backlight, computes dual-link, and records A3 power. Enable paths program PPS, LVDS pipe, sync, border, channel, dither, panel power, and backlight. Disable paths differ between GMCH and PCH split, separating backlight disable and panel power teardown.

## Dependencies
Depends on ACPI/DMI/DDC, VGA switcheroo EDID access, DRM connector/encoder helpers, panel/backlight/pfit helpers, DPLL/FDI asserts, GMBUS, link bandwidth helper, LVDS/PPS/PFIT register definitions, and VBT data.

## Integration Points
Creates the DRM LVDS connector and encoder, attaches panel properties, participates in atomic mode validation/check, and exposes LVDS state to other display code through `intel_get_lvds_encoder()` and `intel_is_dual_link_lvds()`.

## Risks
Legacy platform quirks dominate this file: false LVDS DMI lists, forced dual-link DMI entries, BIOS LVDS register fallback when lid-closed boot leaves registers uninitialized, and different GMCH/PCH split sequences. Missing fixed mode discovery aborts initialization. The visible source has duplicated lines in `intel_pre_enable_lvds()` and a duplicated `.ident` entry in the DMI table, which should be verified.

## Test and Build Signals
Test on pre-gen4, gen4, and PCH-split LVDS systems; DMI quirk systems; EDID present/absent cases; lid-closed boot; single and dual-link panels; backlight enable/disable; suspend/resume; and fixed-mode scaling. Build with `I915` and non-`I915` variants.
