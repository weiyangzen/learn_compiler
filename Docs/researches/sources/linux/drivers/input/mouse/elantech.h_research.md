# Research: sources/linux/drivers/input/mouse/elantech.h

## Purpose

`elantech.h` defines the private protocol constants, hardware range defaults, packet type tags, SMBus bus identifiers, and state structures used by the Elantech PS/2 touchpad implementation. It also declares the detection and initialization entry points consumed by the psmouse core.

## Important APIs/Data Structures

- Query and register constants include `ETP_FW_VERSION_QUERY`, `ETP_CAPABILITIES_QUERY`, `ETP_REGISTER_READ`, `ETP_REGISTER_WRITE`, and `ETP_PS2_CUSTOM_COMMAND`.
- Hardware constants define coordinate ranges for v1/v2, pressure/width limits, max finger count, and packet classifications such as `PACKET_V4_STATUS`, `PACKET_V4_HEAD`, `PACKET_V4_MOTION`, and `PACKET_TRACKPOINT`.
- `ETP_NEW_IC_SMBUS_HOST_NOTIFY()` detects a newer firmware encoding that can support SMBus host notify.
- `struct elantech_device_info` is the queried static/device configuration model.
- `struct elantech_data` is per-device runtime state, including register shadows, parity table, v4 multitouch positions, optional trackpoint input device, and the copied `info`.
- Public functions: `elantech_detect()`, `elantech_init_ps2()`, `elantech_init()`, and `elantech_init_smbus()`.

## Control Flow

The header itself has no executable flow, but its fields directly shape `elantech.c`: detection populates `elantech_device_info`, setup copies it into `elantech_data`, packet decoding uses the packet type constants and max-finger limit, and input setup uses the range/pressure/width constants. The `CONFIG_MOUSE_PS2_ELANTECH` guard makes `elantech_init()` a real function only when the driver is built in; otherwise it returns `-ENOSYS`.

## Dependencies

The structures reference `struct psmouse` and `struct input_dev`, so including code must already have or tolerate those declarations from psmouse/input headers. The file uses `bool`, `BIT`-style constants indirectly through included kernel headers in consumers, and error constants in the fallback inline.

## Integration Points

This header is included by `elantech.c` and `psmouse-base.c`. The psmouse protocol table uses its declared init/detect symbols for PS/2 and SMBus variants. The private data layout is assumed by sysfs register attribute helpers in `elantech.c`, which use field offsets into `struct elantech_data` and `struct elantech_device_info`.

## Risks

Changing constants or structure fields affects binary layout expectations inside the same module, sysfs offset macros, and packet decoder behavior. Coordinate defaults and packet type tags encode hardware knowledge; incorrect edits can break userspace input semantics or cause sync loss. The fallback inline returning `-ENOSYS` must stay aligned with psmouse probing expectations when the driver is configured out.

## Test/Build Signals

Compile signals come from `CONFIG_MOUSE_PS2_ELANTECH` and the consumers in `elantech.c`/`psmouse-base.c`. Runtime validation is indirect: successful firmware query, correct hardware-version classification, correct sysfs register output, and sane multitouch/buttonpad behavior demonstrate that these definitions match the implementation.
