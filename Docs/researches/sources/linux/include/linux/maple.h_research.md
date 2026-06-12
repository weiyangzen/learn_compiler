# Research: sources/linux/include/linux/maple.h

## Purpose
Declares Dreamcast Maple Bus device and driver structures, command/response constants, packet queues, and registration helpers. It is unrelated to the maple tree data structure and instead models a peripheral bus.

## Important APIs/Data Structures
- `enum maple_code` lists Maple command and response opcodes, including device info, reset, block read/write, and condition commands.
- `enum maple_file_errors` defines storage/file error bits returned by Maple devices.
- `struct mapleq` describes a queued bus packet with send/receive buffers, command, length, and target device.
- `struct maple_devinfo`, `struct maple_device`, and `struct maple_driver` model discovered peripherals and matching drivers.
- `maple_getcond_callback()`, `maple_driver_register()`, `maple_driver_unregister()`, `maple_add_packet()`, and `maple_clear_dev()` are the exported operations.

## Control Flow
Drivers register a `maple_driver` for a function code. The bus enumerates `maple_device` instances, queues commands via `maple_add_packet()`, and invokes per-device callbacks when responses arrive. Periodic condition polling can be set up through `maple_getcond_callback()`.

## Dependencies
Includes the architecture-specific `<mach/maple.h>` and uses Linux driver model, lists, atomics, wait queues, and device driver containers.

## Integration Points
Integrates SuperH/Dreamcast platform bus support with Linux device/driver matching. Device-specific drivers attach private data through `maple_get_drvdata()` and `maple_set_drvdata()`.

## Risks
The packet queue exposes raw buffers and byte lengths, so buffer lifetime and length validation are caller-sensitive. Error codes include negative response values and bitmask file errors; confusing those domains can produce bad recovery. The architecture include limits portability.

## Test/Build Signals
Build coverage depends on Maple Bus platform and drivers. Runtime signals are device enumeration, callback delivery, periodic condition reads, block command success, and clean device removal through `maple_clear_dev()`.
