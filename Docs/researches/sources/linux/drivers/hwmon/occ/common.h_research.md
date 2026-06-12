# Research: sources/linux/drivers/hwmon/occ/common.h

## Purpose
This header defines the shared OCC response formats, sensor bookkeeping structures, main OCC instance structure, response status constants, and common function prototypes used by the OCC transports and sysfs/common implementations.

## Important APIs/data structures
- `struct occ_response` describes the common OCC command response with sequence, command type, return status, big-endian data length, payload buffer, and checksum.
- `struct occ_poll_response_header`, `struct occ_sensor_data_block_header`, `struct occ_sensor_data_block`, and `struct occ_poll_response` model the poll response layout.
- `struct occ_sensor` and `struct occ_sensors` store parsed sensor block counts, format versions, and pointers into the current response.
- `struct occ_attribute` wraps `sensor_device_attribute_2` with a fixed-size dynamic name buffer.
- `struct occ` stores bus ownership, response cache, parsed sensors, command callback, locks, hwmon/sysfs state, activity, error tracking, and previous status values for notifications.
- Function prototypes expose activation, setup, shutdown, sysfs setup/teardown, poll notification, and response update helpers.

## Control flow
The header itself has no executable flow. Transport drivers allocate a containing structure with `struct occ`, fill bus-specific fields, and call common functions declared here. Common code updates the response and parsed sensor pointers, while sysfs code reads the same structure to expose OCC status.

## Dependencies
It includes hwmon-sysfs, mutex, and sysfs headers because its public structures embed hwmon attributes, mutexes, attribute groups, and sysfs group arrays. It forward-declares `struct device` for bus device ownership.

## Integration points
The header is the contract between `common.c`, `sysfs.c`, `p8_i2c.c`, and `p9_sbe.c`. It also exposes OCC response status values used by transport command implementations to map firmware return statuses to Linux errors.

## Risks
Packed response structures are protocol-facing and must match OCC firmware layout exactly. `OCC_RESP_DATA_BYTES` sizes the maximum cached payload, so parser bounds checks depend on it. The `struct occ` lock and error fields are shared across common and sysfs code; adding fields without preserving locking expectations can introduce stale status or notification races.

## Test/build signals
Build signals include all OCC source files compiling against the same structure definitions and prototypes. Runtime validation is indirect: successful polling, correct parsing of sensor blocks, valid status sysfs output, and transport response handling all depend on this header matching the firmware protocol.
