# Research: sources/linux/drivers/hid/hid-lg.h

## Purpose

`hid-lg.h` is the shared private header for the Logitech HID driver family in this group. It defines the common driver-data structure used by `hid-lg.c` and declares optional force-feedback initializer entry points implemented by the companion FF files.

## Important APIs and Data Structures

- `struct lg_drv_data` contains `quirks`, the main Logitech driver's bitmask of per-device behavior, and `device_props`, an opaque pointer for device-specific state such as `struct lg4ff_device_entry` from the wheel driver.
- `lgff_init()`, `lg2ff_init()`, and `lg3ff_init()` are declared when their respective Kconfig options are enabled.
- When optional FF configs are disabled, static inline stubs return `-1`, preserving compile-time linkage while making initialization fail if a device is configured to require a disabled helper.

## Control Flow

This header has no runtime control flow. `hid-lg.c` includes it, stores `struct lg_drv_data` with `hid_set_drvdata()`, and calls the declared initializer selected by quirk flags. The optional FF implementation files include the same header to provide the matching function definitions.

## Dependencies

The header assumes `struct hid_device` is visible through the includer; the implementation files include HID headers before this header. It depends on Kconfig symbols `CONFIG_LOGITECH_FF`, `CONFIG_LOGIRUMBLEPAD2_FF`, and `CONFIG_LOGIG940_FF`.

## Integration Points

This is the ABI-like internal contract between the main Logitech driver and `hid-lgff.c`, `hid-lg2ff.c`, `hid-lg3ff.c`, and indirectly `hid-lg4ff.c` through the shared `struct lg_drv_data`. The `device_props` pointer lets `hid-lg.c` remain generic while `hid-lg4ff.c` attaches wheel-specific state.

## Risks

The opaque `void *device_props` has no type safety, so callers and providers must agree on ownership and lifetime. Disabled FF stubs return `-1`, which can make probe fail for a quirked FF device if Kconfig selects are not consistent with the device table. Because this is a private header, structure changes require coordinated edits across all Logitech FF files.

## Test and Build Signals

Build signals are successful compilation of `hid-lg.c` with each FF Kconfig combination. Runtime validation is indirect: devices with enabled FF configs should call real initializers, and devices whose helper is disabled should not be listed with a corresponding quirk unless probe failure is intended.
