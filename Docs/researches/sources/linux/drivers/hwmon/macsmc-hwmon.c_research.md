# Research: sources/linux/drivers/hwmon/macsmc-hwmon.c

## Purpose
This platform driver exposes Apple Silicon SMC telemetry as hwmon sensors. It dynamically builds temperature, voltage, current, power, and fan channels from a device-tree child node under the SMC MFD device.

## Important APIs/Data Structures
`struct macsmc_hwmon` owns the SMC pointer, dynamically built hwmon chip info, channel-info array, and per-type sensor/fan collections. `struct macsmc_hwmon_sensor` stores SMC key metadata, key ID, label, and hwmon attributes. `struct macsmc_hwmon_fan` groups fan speed, min, max, target, and mode keys. Helpers decode SMC `flt ` IEEE-754 and `ioft` 48.16 fixed-point values.

## Control Flow
Probe rejects devices without an OF node, obtains the parent `apple_smc`, allocates state, walks child nodes by prefixes such as `temperature-`, `voltage-`, `current-`, `power-`, and `fan-`, validates SMC keys, allocates NULL-terminated hwmon channel configs, and registers the hwmon device. Reads dispatch by hwmon type to SMC key reads with per-type scaling. Fan target writes are allowed only when the `fan_control` module parameter is enabled and the fan has a mode key.

## Dependencies
The driver depends on the Apple SMC MFD API, OF child-node parsing, hwmon core APIs, platform-device registration, bitfield helpers, and integer float/fixed-point conversion code.

## Integration Points
The compatible is `"apple,smc-hwmon"`. Device-tree properties include `apple,key-id`, `label`, and fan-specific keys `apple,fan-minimum`, `apple,fan-maximum`, `apple,fan-target`, and `apple,fan-mode`. The module parameter `fan_control` gates manual fan target writes.

## Risks
The hwmon surface depends entirely on device-tree sensor metadata and SMC key type discovery. Unsupported key types are skipped or return `-EOPNOTSUPP`. Fan control can be dangerous, so writes are gated and values are checked against SMC min/max, but the driver notes that the SMC itself does no sanity checks. Float conversion clamps overflow to long bounds.

## Test/Build Signals
Tests should cover empty or invalid sensor nodes, dynamic config array termination, label propagation, `flt ` and `ioft` scaling, fan write gating with and without `fan_control`, min/max fan validation, and probe failure when no valid sensors are found.
