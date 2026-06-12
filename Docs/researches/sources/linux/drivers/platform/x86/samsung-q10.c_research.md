# Research: sources/linux/drivers/platform/x86/samsung-q10.c

## Purpose
This legacy platform driver controls backlight brightness for Samsung Q10-related laptops and a Dell Latitude X200 using ACPI EC query methods. It exists for systems whose backlight cannot be controlled through standard ACPI video paths.

## Important APIs/Data Structures
The driver uses a global `ec_handle` from `ec_get_handle()`. `samsungq10_bl_ops` implements only `update_status`, and `samsungq10_dmi_table` lists supported DMI systems. The `force` module parameter bypasses DMI matching.

## Control Flow
`samsungq10_init()` checks DMI unless forced, obtains the EC handle, and creates a bundled platform device/driver. Probe registers a `samsung` backlight device with max brightness 7. `samsungq10_bl_set_intensity()` repeatedly calls EC method `_Q63` to reset/dim to minimum, then calls `_Q64` once per requested brightness step.

## Dependencies
The file depends on ACPI EC access, DMI, platform devices, and the backlight subsystem.

## Integration Points
Userspace interacts through the standard backlight class device. Matching is by DMI, not ACPI ID. The ACPI EC query methods `_Q63` and `_Q64` are the only hardware control interface.

## Risks
Brightness setting is implemented by stepping rather than writing an absolute value, so failures midway can leave the display at an intermediate brightness. The driver assumes `_Q63` and `_Q64` semantics across all DMI matches. `force=1` can bind unsupported hardware.

## Test/Build Signals
Build requires ACPI and backlight support. Runtime validation is a `samsung` backlight device on listed models and successful brightness changes without `_Q63`/`_Q64` ACPI evaluation errors.
