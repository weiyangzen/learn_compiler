# Research: sources/linux/drivers/acpi/fan_attr.c

## Purpose
This file adds sysfs attributes for ACPI fan devices, especially runtime speed reporting and ACPI 4 performance-state introspection.

## Important APIs/Data Structures
- `show_state()` formats one `struct acpi_fan_fps` entry as colon-separated control, trip point, speed, noise, and power data.
- `show_fan_speed()` evaluates `_FST` through `acpi_fan_get_fst()` and exposes the current RPM.
- `show_fine_grain_control()` reports the `_FIF` fine-grained-control flag from `struct acpi_fan`.
- `acpi_fan_create_attributes()` and `acpi_fan_delete_attributes()` are the exported lifecycle helpers.

## Control Flow
- On probe, `fan_core.c` calls `acpi_fan_create_attributes()` for devices with `_FST`.
- The function always creates `fan_speed_rpm`; for ACPI 4 fans it also creates `fine_grain_control` and one `stateN` file per `_FPS` entry.
- If any later sysfs file creation fails, the function unwinds previously created files in reverse order.
- On device removal or probe rollback, `acpi_fan_delete_attributes()` removes the same files.

## Dependencies
- Sysfs attribute helpers and `sysfs_create_file()` / `sysfs_remove_file()`.
- `fan.h` types and `acpi_fan_get_fst()` from `fan_core.c`.
- ACPI device private-data linkage through `acpi_driver_data()`.

## Integration Points
- The sysfs files are attached directly to the ACPI fan device kobject, so userland monitoring tools can inspect firmware-defined fan states.
- `fan_core.c` owns the call sites and the lifetime of `struct acpi_fan`.

## Risks
- Attribute creation assumes `_FST` is valid if `has_fst` is set; malformed firmware responses become read-time errors.
- State formatting uses firmware-supplied values with sentinel handling, so unexpected out-of-range numbers show up as `not-defined` rather than causing hard failure.
- The per-state sysfs file count depends on `_FPS`; very large firmware tables would multiply sysfs entries.

## Test/Build Signals
- Build success depends on the exports declared in `fan.h`.
- Runtime validation is the presence and readability of `fan_speed_rpm`, optional `fine_grain_control`, and `stateN` files under the ACPI fan device.
- Correct rollback on partial failure is an important probe-path signal even though there is no explicit in-file test.
