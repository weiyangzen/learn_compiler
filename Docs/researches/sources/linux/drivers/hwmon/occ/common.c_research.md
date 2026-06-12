# Research: sources/linux/drivers/hwmon/occ/common.c

## Purpose
This file implements the shared IBM OCC hwmon core. It polls the OCC through a transport-provided command callback, parses OCC sensor data blocks, dynamically creates hwmon sysfs attributes, formats sensor readings, manages active/inactive state, and tracks communication or safe-state errors.

## Important APIs/data structures
- Internal packed sensor structures describe TEMP, FREQ, POWR, CAPS, and EXTN payload formats across several OCC versions.
- `occ_poll()` sends the OCC poll command, records transfer errors, handles error thresholds, and detects prolonged OCC safe state.
- `occ_update_response()` rate-limits polling to `OCC_UPDATE_FREQUENCY` under `occ->lock`.
- `occ_show_temp_*()`, `occ_show_freq_*()`, `occ_show_power_*()`, `occ_show_caps_*()`, and `occ_show_extended()` format dynamic attributes from the cached response.
- `occ_setup_sensor_attrs()` counts supported sensor formats and allocates `struct occ_attribute` entries with dynamic names.
- `occ_parse_poll_response()` walks OCC sensor blocks by eye-catcher and stores pointers into `occ->resp`.
- Exported `occ_active()`, `occ_setup()`, `occ_shutdown()`, and `occ_update_response()` provide the lifecycle used by transports and sysfs helpers.

## Control flow
Transport probe initializes `struct occ` and calls `occ_setup()`. Setup initializes locking, installs status sysfs, and usually activates polling immediately unless `ibm,no-poll-on-init` is set. Activation performs an initial poll, parses block metadata, builds attributes, and registers the hwmon device. Later sysfs sensor reads call `occ_update_response()`, which either polls the OCC or reuses the last response until the rate limit expires. Deactivation unregisters hwmon but leaves management sysfs available.

## Dependencies
The file depends on hwmon, hwmon-sysfs, sysfs, device properties, jiffies, mutexes, unaligned big-endian access, math helpers, and `common.h`. It depends on a transport-specific `occ->send_cmd()` implementation to perform actual bus I/O.

## Integration points
`p8_i2c.c` and `p9_sbe.c` provide `send_cmd`, sample-time, poll command data, and bus device ownership before calling `occ_setup()`. `sysfs.c` contributes the status/control sysfs group and receives `occ_sysfs_poll_done()` notifications after each poll. The hwmon core receives dynamically generated attributes based on the live OCC response.

## Risks
Sensor data pointers are offsets into `occ->resp`, so the response layout must remain valid and block-length validation must prevent overrun. Dynamic attribute counts must match the later allocation/fill loops exactly. OCC safe state only becomes an error after a timeout, and transfer errors only become final after the threshold, so tests must account for delayed error reporting. Unsupported sensor versions are silently suppressed by setting sensor counts to zero.

## Test/build signals
Build signals include exported symbols resolving for both transports. Runtime signals include initial poll success, code-level log output, expected dynamic hwmon attributes for each sensor block, one-second poll rate limiting, writable power cap user command behavior, sysfs notifications on OCC state changes, and clean hwmon unregistration on inactive/remove.
