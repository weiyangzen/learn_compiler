# Research: sources/linux/drivers/platform/chrome/cros_ec_sensorhub.c

## Purpose

This file is the ChromeOS EC sensorhub platform driver. It detects whether an EC exposes motion sensors, enumerates those sensors by type, creates child platform devices for individual IIO sensor drivers, and enables the sensor FIFO ring support when firmware advertises it.

## Important APIs/Data Structures

- `struct cros_ec_sensorhub` holds shared EC command buffers, command lock, sensor count, FIFO/ring state, and references to the parent `struct cros_ec_dev`.
- `cros_ec_sensorhub_allocate_sensor()` registers a child platform device with `struct cros_ec_sensor_platform` carrying the EC sensor index.
- `cros_ec_sensorhub_register()` queries `MOTIONSENSE_CMD_INFO` for each sensor and maps EC sensor types to child names such as `cros-ec-accel`, `cros-ec-gyro`, and `cros-ec-light`.
- `cros_ec_sensorhub_probe()` owns feature detection, sensor-count retrieval, ring allocation/add, and legacy fallback.
- Suspend/resume call `cros_ec_sensorhub_ring_fifo_enable()` when FIFO support is present.

## Control Flow

- Probe allocates one reusable `struct cros_ec_command` large enough for motion-sense parameters and maximum responses, initializes `struct cros_ec_sensorhub`, and checks `EC_FEATURE_MOTION_SENSE`.
- In normal sensorhub mode it calls `cros_ec_get_sensor_count()`, rejects zero sensors, optionally prepares FIFO support, enumerates sensor info, registers child devices, and then enables ring handling for FIFO-capable ECs.
- Sensor info queries retry `-EBUSY` up to `CROS_EC_CMD_INFO_RETRIES` because EC sensor initialization can lag driver probing.
- If two or more accelerometers are found, `ec->has_kb_wake_angle` is set so sysfs can expose the keyboard wake angle attribute.
- If refined tablet-mode hysteresis is advertised, an additional `cros-ec-lid-angle` child is registered.
- If motion-sense feature is absent, the driver assumes legacy mode and registers two `cros-ec-accel-legacy` children.

## Dependencies

- Chrome EC command/protocol helpers and sensorhub platform data.
- Child platform drivers for the registered names provide actual sensor functionality.
- FIFO support implemented in `cros_ec_sensorhub_ring.c`.
- Kernel platform-device registration and devm cleanup actions.

## Integration Points

- Parent data comes from the Chrome EC MFD/core device through `dev_get_drvdata(dev->parent)`.
- Child platform devices consume `struct cros_ec_sensor_platform::sensor_num` to address a specific EC sensor.
- `cros_ec_sysfs.c` reads `ec->has_kb_wake_angle` set here to decide sysfs attribute visibility.
- The FIFO ring registers an event notifier on the parent EC when enabled.

## Risks

- The reusable command buffer is shared by sensorhub code and protected by `cmd_lock`; ring users must respect that lock.
- Unknown EC sensor types are skipped, so firmware adding new types requires driver updates before child devices appear.
- Legacy fallback assumes exactly two accelerometers when motion-sense feature is absent.
- Sensor info retry behavior hides transient busy state but can delay probe by repeated sleeps.
- Child device names are ABI-relevant for platform driver matching.

## Test/Build Signals

- Build signal is the `cros-ec-sensorhub` platform driver registration.
- Runtime logs report sensor info failures, unknown sensor types, zero sensor count, and retry counts.
- Functional signals include child platform devices appearing for each EC sensor and FIFO events reaching registered IIO callbacks when `EC_FEATURE_MOTION_SENSE_FIFO` is set.
