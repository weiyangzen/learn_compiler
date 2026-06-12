# Research: sources/linux/drivers/hwmon/occ/Kconfig

## Purpose
This Kconfig file defines the build-time configuration options for IBM On-Chip Controller hwmon support. It separates POWER8 I2C transport support, POWER9/POWER10 SBE-over-FSI transport support, and the shared OCC hwmon core.

## Important APIs/data structures
- `config SENSORS_OCC_P8_I2C` is a tristate option for POWER8 OCC monitoring through I2C, depends on `I2C`, and selects `SENSORS_OCC`.
- `config SENSORS_OCC_P9_SBE` is a tristate option for POWER9/P10 OCC monitoring through SBE FIFO on FSI, depends on `FSI_OCC`, and selects `SENSORS_OCC`.
- `config SENSORS_OCC` is an internal tristate selected by the transport drivers to build common support.

## Control flow
There is no runtime control flow. During configuration, selecting one of the transport drivers causes the common OCC support option to be selected, which in turn drives Makefile object inclusion.

## Dependencies
The P8 option depends on the I2C subsystem. The P9/P10 option depends on FSI OCC support. Both rely on generic hwmon infrastructure through the source files selected by `SENSORS_OCC`.

## Integration points
The symbols feed `sources/linux/drivers/hwmon/occ/Makefile`, where `SENSORS_OCC` builds the common module and each transport symbol builds its own module. Help text documents that these drivers run on a BMC connected to the processor rather than on the POWER processor itself.

## Risks
If a transport option fails to select `SENSORS_OCC`, transport objects would link without shared symbols. If dependencies are loosened incorrectly, the transport can be offered when required I2C or FSI APIs are unavailable. Module names in the help text should stay aligned with the Makefile targets.

## Test/build signals
Configuration tests should show `SENSORS_OCC` selected automatically when either transport is enabled. Build output should produce `occ-hwmon-common`, `occ-p8-hwmon`, or `occ-p9-hwmon` according to selected symbols, with dependency prompts hidden when I2C or FSI_OCC is unavailable.
