# Research: sources/linux/arch/powerpc/platforms/powernv/opal-sensor.c

## Purpose
`opal-sensor.c` provides synchronous-looking kernel helpers for reading OPAL sensor values and creates the `opal-sensor` platform device.

## Important APIs/Data Structures
- `opal_get_sensor_data()`: exported 32-bit sensor read helper.
- `opal_get_sensor_data_u64()`: exported 64-bit helper with fallback to 32-bit reads when `OPAL_SENSOR_READ_U64` is unavailable.
- `opal_sensor_init()`: creates the `opal-sensor` platform device from `/ibm,opal/sensors`.

## Control Flow
- Both read helpers allocate an OPAL async token, submit `opal_sensor_read()` or `opal_sensor_read_u64()`, wait if the call completes asynchronously, convert big-endian payloads, and release the token.
- `OPAL_WRONG_STATE` is translated to `-EIO`.
- `opal_sensor_init()` errors out if the DT node is missing; otherwise it creates a platform device and returns its status.

## Dependencies
- OPAL async completion and sensor firmware APIs.
- OF platform device creation and Linux error handling.

## Integration Points
- The exported sensor helpers are intended for other PowerNV drivers that already know a sensor handle from DT.
- `opal.c` invokes `opal_sensor_init()` during global OPAL initialization.

## Risks
- Sensor handles are opaque firmware identifiers; misuse by callers returns firmware errors without extra validation.
- Fallback from 64-bit to 32-bit reads can truncate semantics for sensors that conceptually exceed 32 bits if firmware lacks the newer token.

## Test/Build Signals
- Exported GPL symbols provide the build-time contract.
- Successful platform device creation and clean async completion paths are the runtime health indicators.
