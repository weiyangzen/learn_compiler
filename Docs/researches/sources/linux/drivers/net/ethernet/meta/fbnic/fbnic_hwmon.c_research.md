# Research: sources/linux/drivers/net/ethernet/meta/fbnic/fbnic_hwmon.c

## Purpose
`fbnic_hwmon.c` registers a hwmon device for fbnic temperature and voltage readings. It exposes read-only sensor channels backed by fbnic MAC sensor operations.

## Important APIs/Data Structures
- `fbnic_hwmon_sensor_id()` maps `hwmon_temp` to `FBNIC_SENSOR_TEMP` and `hwmon_in` to `FBNIC_SENSOR_VOLTAGE`.
- `fbnic_hwmon_is_visible()` exposes `temp_input` and `in_input` as read-only sysfs attributes.
- `fbnic_hwmon_read()` dispatches sensor reads to `fbd->mac->get_sensor()`.
- `fbnic_hwmon_register()` registers `"fbnic"` with `hwmon_device_register_with_info()`.
- `fbnic_hwmon_unregister()` unregisters the hwmon device and clears `fbd->hwmon`.

## Control Flow
Registration exits early if hwmon is not reachable. If available, it registers channel info and stores the returned device pointer unless registration fails. hwmon core calls visibility and read callbacks for supported channels. Reads translate the hwmon channel type to an fbnic sensor ID and call the MAC implementation. Unregister tears down only when hwmon support and a registered device are present.

## Dependencies
- Linux hwmon subsystem.
- `fbnic.h` for `struct fbnic_dev` and device logging.
- `fbnic_mac.h` for sensor IDs and MAC operation declarations.

## Integration Points
- Driver probe/startup registers hwmon after `fbd->mac` is available.
- MAC implementations provide the actual sensor read method, which may use firmware TSENE mailbox support or direct hardware access.
- User space reads values through standard hwmon sysfs paths.

## Risks
- Sensor reads depend on `fbd->mac` and `get_sensor` being valid for the device variant.
- If firmware/mailbox-backed sensor reads are unavailable, hwmon reads can fail even though registration succeeded.
- Only two channel types are supported; any future sensors need channel info, visibility, and ID mapping updates.

## Test/Build Signals
- Build requires CONFIG_HWMON-compatible APIs and MAC sensor identifiers.
- Runtime signals include a registered `fbnic` hwmon device, readable `temp*_input` and `in*_input` attributes, and graceful absence when hwmon is not reachable.
- Failure testing should verify registration errors log a notice and leave `fbd->hwmon` null.
