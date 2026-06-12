# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_hwmon.c

## Purpose
`ice_hwmon.c` exposes ICE internal temperature readings through the Linux hwmon subsystem. It registers a read-only temperature sensor for supported devices and maps firmware sensor thresholds to hwmon attributes.

## Important APIs/Data Structures
- `ice_hwmon_init()` registers the hwmon device named `ice` when internal temperature reading is supported.
- `ice_hwmon_exit()` unregisters `pf->hwmon_dev`.
- `ice_hwmon_read()` handles `hwmon_temp` attributes by issuing `ice_aq_get_sensor_reading()` and returning millidegree Celsius values.
- `ice_hwmon_is_visible()` exposes `temp_input`, `temp_max`, `temp_crit`, and `temp_emergency` as read-only (`0444`).
- `ice_chip_info`, `ice_hwmon_ops`, and `ice_hwmon_info` describe the hwmon interface.
- `TEMP_FROM_REG(reg)` converts raw degree units to hwmon millidegrees.

## Control Flow
1. `ice_hwmon_init()` calls `ice_is_internal_reading_supported()`.
2. Support is restricted to PF 0 and devices whose capabilities include `ICE_SENSOR_SUPPORT_E810_INT_TEMP_BIT`.
3. The hwmon device is registered with `hwmon_device_register_with_info()`, using the PF as driver data.
4. On sysfs reads, hwmon calls `ice_hwmon_read()`, which fetches a sensor response and selects the requested temperature or threshold field.
5. `ice_hwmon_exit()` unregisters the hwmon device if present.

## Dependencies
- Linux hwmon subsystem.
- ICE AdminQ sensor command `ice_aq_get_sensor_reading()` and response structure `struct ice_aqc_get_sensor_reading_resp`.
- Device capabilities in `pf->hw.dev_caps.supported_sensors`.
- PF driver data association via `dev_get_drvdata()`.

## Integration Points
- Declared through `ice_hwmon.h` and called from ICE device initialization/removal paths.
- Stores the registered hwmon device pointer in `pf->hwmon_dev`.
- Uses firmware capabilities to avoid exposing unsupported sensors on secondary PFs or older firmware.

## Risks
- Only PF 0 reports chip temperature; initializing on other PFs would duplicate or misrepresent a chip-wide sensor.
- Sensor reads are synchronous AdminQ operations from hwmon read context and can fail if firmware is unavailable or resetting.
- `TEMP_FROM_REG()` assumes the firmware returns whole degrees Celsius.
- The code does not cache readings, so frequent userspace polling maps directly to firmware sensor commands.

## Test/Build Signals
- Build requires `CONFIG_ICE_HWMON`, Linux hwmon headers, and the ICE AdminQ sensor command.
- Runtime validation: supported hardware should expose read-only hwmon temp attributes; unsupported PFs/firmware should not register a device.
- Failure signals include ratelimited warnings from `ice_hwmon_read()` and registration warning logs from `ice_hwmon_init()`.
