# Research: sources/linux/drivers/dio/dio-sysfs.c

## Purpose
Provides sysfs attributes for DIO devices so userspace can inspect discovered board identity, interrupt level, descriptive name, and resource window.

## Important APIs/data structures
- Read handlers:
  - `dio_show_id()`
  - `dio_show_ipl()`
  - `dio_show_secid()`
  - `dio_show_name()`
  - `dio_show_resource()`
- Device attributes: `id`, `ipl`, `secid`, `name`, `resource`.
- Exported helper: `dio_create_sysfs_dev_files()`.

## Control flow
Each show handler converts `struct device *` to `struct dio_dev *` and formats one field into the sysfs buffer. `dio_create_sysfs_dev_files()` installs all five attributes on a newly registered DIO device and fails fast if any `device_create_file()` call fails.

## Dependencies
- `<linux/dio.h>` for `struct dio_dev`, conversion helpers, and resource accessors.
- Generic sysfs/device attribute APIs.

## Integration points
- Invoked by `dio_init()` after each DIO device is registered.
- Exposes the discovery data populated in `dio.c` to userspace tooling.

## Risks
- Uses a chain of `device_create_file()` calls without cleanup of earlier attributes on later failure, so partial sysfs state is possible if one attribute creation fails.
- Formatting uses `sprintf()` rather than the newer `sysfs_emit()` pattern.

## Test/build signals
- Runtime signal: every discovered DIO device should gain `id`, `ipl`, `secid`, `name`, and `resource` attributes.
- Failure signal: `dio.c` logs an error if this helper returns non-zero during enumeration.
