# Research: sources/linux/drivers/gpu/drm/drm_privacy_screen_x86.c

## Purpose

This file seeds DRM privacy-screen lookup entries for x86 systems with known firmware/platform privacy-screen providers. It detects supported machine-specific providers at init time and registers one static lookup entry with the privacy-screen core.

## Important APIs/Data Structures

`struct arch_init_data` pairs a `struct drm_privacy_screen_lookup` with a detection callback. The static `arch_lookup` stores the active lookup copy because `arch_init_data` is marked `__initconst`.

Detection support is conditional: ThinkPad systems use ACPI embedded-controller method probing when `CONFIG_THINKPAD_ACPI` is enabled, and ChromeOS systems use `acpi_dev_present("GOOG0010", ...)` when `CONFIG_CHROMEOS_PRIVACY_SCREEN` is enabled.

## Control Flow

`drm_privacy_screen_lookup_init()` iterates the architecture table. The first detector that returns true logs the provider name, copies the lookup into `arch_lookup`, adds it to the privacy-screen lookup list, and stops. `drm_privacy_screen_lookup_exit()` removes the registered lookup if one was installed.

For ThinkPad detection, the file finds the ACPI embedded controller device `PNP0C09`, evaluates `HKEY.GSSS`, and tests bit `0x10000` in the returned integer. ChromeOS detection just checks for the `GOOG0010` ACPI device.

## Dependencies

The file depends on ACPI helpers, x86 conditional compilation, optional ThinkPad/ChromeOS provider Kconfig symbols, and `drm_privacy_screen_lookup_add()` / `drm_privacy_screen_lookup_remove()` from the privacy-screen core.

## Integration Points

The lookup providers named here must match provider device names registered by platform drivers, such as `privacy_screen-thinkpad_acpi` or `privacy_screen-GOOG0010:00`. DRM connector privacy-screen consumers later resolve these static lookups through `drm_privacy_screen_get()`.

## Risks

Only one matching entry is registered because init breaks after the first detector. Detection is ACPI- and provider-name-sensitive; firmware changes or device-name mismatches break lookup. The file has no non-x86 behavior because all logic is guarded by `CONFIG_X86`.

## Test/Build Signals

Build signals depend on `CONFIG_X86`, `CONFIG_THINKPAD_ACPI`, and `CONFIG_CHROMEOS_PRIVACY_SCREEN`. Runtime signals include the `Found '<provider>' privacy-screen provider` info log and successful privacy-screen provider resolution by DRM connectors on matching systems.
