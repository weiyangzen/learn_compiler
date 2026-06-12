# Research: sources/linux/drivers/iio/common/scmi_sensors/Kconfig

## Purpose
This Kconfig file defines support for IIO devices backed by ARM SCMI sensors.

## Important APIs/Data Structures
The main symbol is `IIO_SCMI`, a tristate labeled "IIO SCMI". It depends on `ARM_SCMI_PROTOCOL` and selects `IIO_BUFFER` and `IIO_KFIFO_BUF`.

## Control Flow
Kconfig presents an "IIO SCMI Sensors" menu. Enabling the symbol builds the SCMI IIO driver that discovers suitable SCMI sensors at runtime.

## Dependencies
It depends on the ARM SCMI protocol stack and IIO buffering support.

## Integration Points
The adjacent Makefile builds `scmi_iio.o` for this symbol. Runtime integration happens on SCMI protocol devices exposing sensor protocol data.

## Risks
The file has visible indentation with spaces before some dependency/help lines; Kconfig tolerates whitespace, but style drift can obscure reviews. The help text mentions accelerometer and gyroscope support only, matching the C file's filtering.

## Test/Build Signals
Configuration and build should succeed when `ARM_SCMI_PROTOCOL` is enabled. Runtime validation requires an SCMI platform with 3-axis accelerometer or gyroscope sensors.
