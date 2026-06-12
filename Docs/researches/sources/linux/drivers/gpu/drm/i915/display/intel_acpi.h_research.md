# Research: sources/linux/drivers/gpu/drm/i915/display/intel_acpi.h

## Purpose

`intel_acpi.h` declares the i915 display ACPI integration APIs and provides no-op stubs when ACPI is disabled.

## Important APIs and data structures

- DSM lifecycle and probing: `intel_register_dsm_handler()` and `intel_unregister_dsm_handler()`.
- BIOS DSM query: `intel_dsm_get_bios_data_funcs_supported()`.
- Connector ACPI identity: `intel_acpi_device_id_update()` and `intel_acpi_assign_connector_fwnodes()`.
- ACPI video/backlight registration: `intel_acpi_video_register()`.
- The only type dependency is a forward declaration of `struct intel_display`.

## Control flow

With `CONFIG_ACPI`, callers bind to the implementations in `intel_acpi.c`. Without ACPI, all functions compile as static inline no-ops, so display initialization can call them unconditionally.

## Dependencies

The header has no includes. Its implementation depends on Linux ACPI, PCI, DRM connector, and i915 display definitions.

## Integration points

This header is used by display initialization and connector setup code that needs ACPI services without hard-requiring ACPI support at build time.

## Risks

- Non-ACPI builds silently skip connector fwnode assignment, DSM probing, and ACPI backlight registration through stubs.
- Callers must not rely on side effects unless `CONFIG_ACPI` is enabled.

## Test/build signals

- Compile both ACPI and non-ACPI configurations.
- Runtime behavior is verified through the implementation in `intel_acpi.c`.
