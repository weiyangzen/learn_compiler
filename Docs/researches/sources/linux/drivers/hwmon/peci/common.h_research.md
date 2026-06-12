# Research: sources/linux/drivers/hwmon/peci/common.h

## Purpose
This header provides small shared caching primitives for PECI hwmon sensor values.

## Important APIs/Data Structures
- `PECI_HWMON_UPDATE_INTERVAL` defines the cache lifetime as one second in jiffies.
- `struct peci_sensor_state` stores validity and last-update jiffies.
- `struct peci_sensor_data` stores a milli-unit signed value plus cache state.
- `peci_sensor_need_update()` returns true when a value is invalid or older than the update interval.
- `peci_sensor_mark_updated()` marks a cached value valid and records the current jiffies.

## Control Flow
The header has only inline helper control flow. PECI drivers call `peci_sensor_need_update()` before issuing bus reads and call `peci_sensor_mark_updated()` after successfully updating cached state.

## Dependencies
- Uses `linux/types.h`, `jiffies`, `time_after()`, and `HZ` from included kernel context.
- Included by both PECI CPU and DIMM temperature drivers.

## Integration Points
- Standardizes cache semantics for `cputemp.c` target temperature, die/DTS/core sensors, and `dimmtemp.c` DIMM temperatures and thresholds.
- Keeps each sensor cache independent so a failed update of one channel does not invalidate unrelated channels.

## Risks
- The helper relies on callers to include the headers that define `jiffies` and `time_after()`.
- Values are marked valid only by explicit caller action; any path that updates a cached value but skips `peci_sensor_mark_updated()` will cause repeated hardware reads.

## Test/Build Signals
- Compile coverage comes from both PECI clients including the header.
- Runtime behavior should show PECI reads rate-limited to roughly once per second per sensor while sysfs reads return cached milli-unit values between updates.
