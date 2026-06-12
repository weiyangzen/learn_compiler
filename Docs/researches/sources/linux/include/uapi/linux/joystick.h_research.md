# Research: sources/linux/include/uapi/linux/joystick.h

## Purpose
`joystick.h` defines the legacy Linux joystick character-device ABI, including event records, ioctls for device metadata and mappings, correction data, and older calibration structures.

## Important APIs/Data Structures
The core event structure is `struct js_event`, carrying timestamp, value, event type, and control number. `struct js_corr` describes axis correction coefficients. Legacy structures include `JS_DATA_TYPE`, `JS_DATA_SAVE_TYPE_32`, and `JS_DATA_SAVE_TYPE_64`. Ioctls provide driver version, axis/button counts, device name, correction get/set, axis map get/set, and button map get/set.

## Control Flow
Applications read `js_event` records from `/dev/input/js*`, treating `JS_EVENT_INIT` as initial-state reports and button/axis bits as live input. Setup code may query counts/name and adjust mappings or correction data with ioctls before consuming events.

## Dependencies
The header includes `<linux/types.h>` and `<linux/input.h>` for axis/button constants such as `ABS_CNT`, `KEY_MAX`, and `BTN_MISC`.

## Integration Points
It integrates with the input subsystem's joystick compatibility devices, game/controller applications, calibration tools, and libraries that still support `/dev/input/js*` in addition to evdev.

## Risks
This is a legacy ABI; modern applications often prefer evdev. Mapping ioctl buffer sizes depend on constants from `linux/input.h`. Event timestamps and axis values are limited compared with newer interfaces, and correction semantics are driver-specific.

## Test/Build Signals
Build checks should compile ioctl calls with mapping array sizes. Runtime tests should query version/name/counts, read initial events, move axes/buttons, and verify mapping ioctls preserve expected values on devices that allow writes.
