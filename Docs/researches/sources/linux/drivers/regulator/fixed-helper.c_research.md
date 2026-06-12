# Research: sources/linux/drivers/regulator/fixed-helper.c

## Purpose

`fixed-helper.c` provides a helper to dynamically create an always-on fixed-voltage regulator platform device with supplied consumer mappings.

## Important APIs and Data Structures

- `struct fixed_regulator_data` bundles `fixed_voltage_config`, `regulator_init_data`, and an embedded `platform_device`.
- `regulator_fixed_release()` frees the duplicated supply name and containing allocation when the platform device is released.
- `regulator_register_always_on()` allocates and registers a `reg-fixed-voltage` platform device configured as boot-enabled and always-on.

## Control Flow

The helper allocates the combined data object, duplicates the regulator name, fills fixed-voltage config and regulator init constraints, embeds consumer supply mappings, initializes the platform device name/id/platform data/release callback, registers the platform device, and returns the platform-device pointer. Allocation failures return `NULL`.

## Dependencies

- Platform-device core, fixed regulator platform data (`linux/regulator/fixed.h`), regulator machine constraints, slab allocation, and string helpers.
- The fixed-voltage platform driver in `fixed.c` must be registered to bind the created device.

## Integration Points

- Produces a platform device named `reg-fixed-voltage`, consumed by the fixed regulator driver.
- Lets board or core code register always-on fixed regulators without hand-writing a full platform device.
- Passes consumer supply mappings through `regulator_init_data`.

## Risks

- The return value of `platform_device_register()` is ignored; callers may receive a pointer even if registration failed.
- The helper owns the embedded platform device allocation and relies on the release callback for cleanup.
- Only always-on, boot-enabled, fixed-voltage behavior is represented.

## Test and Build Signals

- Build with fixed regulator platform data and platform-device support.
- Tests should create a helper regulator, verify the fixed driver binds, constraints are always-on, and consumer supplies resolve.
- Failure tests should cover allocation/name duplication failure and platform-device registration failure behavior.
