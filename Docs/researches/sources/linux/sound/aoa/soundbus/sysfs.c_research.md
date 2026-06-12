# Research: sources/linux/sound/aoa/soundbus/sysfs.c

## Purpose
`sysfs.c` provides the sysfs attributes exposed for Apple AOA soundbus devices. It reports each device's OF node name, OF device type, and modalias used by module autoloading or codec/fabric matching.

## Important APIs/Data Structures
- `modalias_show()` emits `soundbus_dev.modalias` when set, otherwise synthesizes an OF-style modalias from node name and device type.
- `name_show()` emits the Open Firmware node name.
- `type_show()` emits the Open Firmware device type.
- `DEVICE_ATTR_RO()` creates read-only `modalias`, `name`, and `type` attributes.
- `soundbus_dev_attrs[]` exports the attribute list for the soundbus device type.

## Control Flow
When userspace reads an attribute, the device is converted to `struct soundbus_dev` with `to_soundbus_device()`. The backing `platform_device` and OF node provide node metadata. `modalias_show()` chooses the provider-specified modalias first and falls back to a generated `of:N...T...` string.

## Dependencies
- Linux sysfs/device attribute helpers and `sysfs_emit()`.
- Open Firmware node helpers, especially `of_node_get_device_type()`.
- `soundbus.h` for `struct soundbus_dev` and conversion helpers.

## Integration Points
- Used by the generic soundbus registration path to populate per-device sysfs files.
- I2S core sets modalias strings such as `sound-layout-*` or `aoa-device-id-*`; this file exposes them.
- Userspace module loading can consume the modalias value.

## Risks
- Fallback modalias generation assumes the OF node and device type are valid for the lifetime of the read.
- The file comments include a `FIX UP` note, suggesting the include layering may not be ideal.
- If providers leave modalias empty, matching behavior depends on the fallback OF string being sufficient.

## Test/Build Signals
- Build coverage requires soundbus core compilation.
- Runtime validation is reading `/sys/.../name`, `/sys/.../type`, and `/sys/.../modalias` for registered soundbus devices.
- Expected I2S devices should show explicit layout/device-id modaliases when the core discovered metadata.
