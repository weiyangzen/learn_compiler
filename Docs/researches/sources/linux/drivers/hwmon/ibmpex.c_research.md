# Research: sources/linux/drivers/hwmon/ibmpex.c

## Purpose

`ibmpex.c` implements an IBM PowerExecutive hwmon driver. It talks to a BMC-specific IPMI interface, discovers power and temperature sensors by querying BMC metadata, and creates hwmon sysfs attributes for current, highest, and lowest readings plus a reset control for high/low history.

## Important APIs and Data Structures

- `struct ibmpex_sensor_data` tracks whether a BMC sensor is used, its multiplier, three cached values, and the generated `sensor_device_attribute_2` objects.
- `struct ibmpex_bmc_data` is per-IPMI-interface state: IPMI user/address/message buffers, completion, BMC device, lock, version fields, sensor array, cache validity, and list node.
- `struct ibmpex_driver_data` holds the global BMC list, IPMI SMI watcher, and IPMI receive handler.
- IPMI command constants cover version, sensor count, sensor name, reset high/low, and sensor data requests through netfn `0x3A`, command `0x3C`.
- `ibmpex_ver_check()`, `ibmpex_query_sensor_count()`, `ibmpex_query_sensor_name()`, `ibmpex_query_sensor_data()`, and `ibmpex_reset_high_low_data()` implement the BMC protocol.
- `create_sensor()` dynamically allocates hwmon attribute names such as `power1_average_highest` or `temp1_input_lowest`.

## Control Flow

Module initialization registers an IPMI SMI watcher. `ibmpex_register_bmc()` allocates per-BMC state when an interface appears, creates an IPMI user, initializes message fields and completion, checks the PowerExecutive protocol version, registers a legacy hwmon device on the BMC device, links the state into the global list, and calls `ibmpex_find_sensors()`.

Sensor discovery first queries the total sensor count. It then queries each sensor name and classifies it by a three-byte prefix: `pwr` for power or `tem` for temperature. Power sensor scaling depends on protocol major version or a `AC` watt signature in the sensor id. For each recognized sensor, the driver creates three read-only sysfs files for current, highest, and lowest values.

Reads call `ibmpex_update_device()`, which refreshes all active sensors at most every two seconds. It asks the BMC for each sensor's data and extracts values at offsets 16, 18, and 20. The sysfs show path multiplies cached values by the per-sensor multiplier. Writing to `reset_high_low` sends the BMC reset command and returns the write count.

On BMC removal or module exit, the driver removes all generated files, frees generated names and sensor arrays, unregisters hwmon, destroys the IPMI user, unlinks the object, and frees state.

## Dependencies

- Linux IPMI SMI watcher and message APIs.
- hwmon legacy registration with explicit sysfs file creation.
- Kernel completions, mutexes, jiffies cache checks, and dynamic allocation helpers.
- IBM BMC PowerExecutive command protocol and known DMI module aliases for IBM System x products.

## Integration Points

- Exports a BMC-level hwmon device rather than one child per sensor.
- Sysfs attribute naming follows hwmon conventions: `tempN_input`, `tempN_input_highest`, `tempN_input_lowest`, `powerN_average`, and related suffixes.
- `reset_high_low` is a write-only hwmon control that resets BMC-maintained extrema.
- IPMI interface hotplug is the discovery and teardown mechanism.

## Risks

- IPMI queries use `wait_for_completion()` without an explicit timeout, so a missing response can hang the caller path.
- The receive buffer is fixed inside `struct ibmpex_bmc_data`; `ibmpex_msg_handler()` copies `msg->msg.data_len - 1` bytes without a visible local length clamp, relying on protocol and IPMI core behavior.
- Dynamic sysfs names must be freed on all error paths; `ibmpex_find_sensors()` handles partial cleanup but future edits could easily leak names.
- Sensor classification depends on opaque BMC name prefixes and watt signatures, so firmware naming changes can hide sensors or apply wrong scaling.
- The high/low reset write ignores input content and always sends the reset command if the sysfs store path is called.

## Test and Build Signals

- Build requires IPMI and hwmon infrastructure.
- Runtime probe success logs the sensor interface version and date.
- Manual testing needs IBM BMC firmware with PowerExecutive support or a protocol emulator.
- Good functional signals are generated temp/power attributes for recognized sensors, refresh behavior no faster than `REFRESH_INTERVAL`, correct history reset behavior, and full attribute removal when the IPMI interface disappears.
