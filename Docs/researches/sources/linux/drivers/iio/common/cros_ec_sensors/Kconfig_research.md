# Research: sources/linux/drivers/iio/common/cros_ec_sensors/Kconfig

## Purpose
This Kconfig file defines ChromeOS EC sensor hub support symbols for IIO: the shared core, contiguous 3-axis sensors, lid-angle sensor, and activity-event sensor.

## Important APIs/Data Structures
The key symbols are `IIO_CROS_EC_SENSORS_CORE`, `IIO_CROS_EC_SENSORS`, `IIO_CROS_EC_SENSORS_LID_ANGLE`, and `IIO_CROS_EC_ACTIVITY`. The core depends on `SYSFS` and `CROS_EC_SENSORHUB` and selects IIO buffer and triggered-buffer support.

## Control Flow
Kconfig presents the core option first, then feature drivers that depend on it. Selecting a feature driver pulls in or requires the shared core build.

## Dependencies
It depends on ChromeOS EC sensor hub platform support and IIO buffering infrastructure. The concrete modules are built by the adjacent Makefile.

## Integration Points
Platform drivers in this directory use the core exports declared in the public ChromeOS EC IIO header. This Kconfig controls whether those platform drivers are available.

## Risks
Incorrect dependencies can expose drivers without required EC host-command or IIO buffering support. The activity driver is event-oriented and depends on a sufficiently capable EC even though Kconfig only checks the shared core.

## Test/Build Signals
Configuration tests should verify that enabling each symbol builds the expected module and that disabling the core prevents dependent drivers. Runtime validation needs ChromeOS EC sensorhub devices.
