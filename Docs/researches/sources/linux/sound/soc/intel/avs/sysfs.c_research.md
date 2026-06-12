# Research: sources/linux/sound/soc/intel/avs/sysfs.c

## Purpose
`sysfs.c` exposes a small AVS sysfs attribute group for firmware metadata. In this file, the only attribute is a read-only firmware version string under an `avs` group.

## Important APIs/data structures
- `fw_version_show()` formats `adev->fw_cfg.fw_version` as `major.minor.hotfix.build`.
- `DEVICE_ATTR_RO(fw_version)` declares the read-only device attribute.
- `avs_fw_attrs`, `avs_attr_group`, and exported `avs_attr_groups` form the attribute group array used by device registration.

## Control flow
- A sysfs read calls `fw_version_show()`.
- The function converts the generic device pointer to `struct avs_dev`, reads the cached firmware version, and emits one newline-terminated string with `sysfs_emit()`.

## Dependencies
- Depends on `<linux/sysfs.h>` and `avs.h`.
- Assumes firmware configuration has already populated `adev->fw_cfg.fw_version` through IPC setup.

## Integration points
- Device registration code can attach `avs_attr_groups` to expose `/sys/.../avs/fw_version`.
- The attribute is a user-visible signal of successful firmware config retrieval.

## Risks
- If firmware config retrieval failed or has not happened yet, the attribute will show zeroed/stale cached values.
- The sysfs ABI is user visible; renaming or reformatting `fw_version` would affect scripts.

## Test/build signals
- Build validates the exported group symbol and `to_avs_dev()` conversion.
- Runtime test is reading the `avs/fw_version` sysfs file after firmware boot and confirming it matches firmware logs/config.
