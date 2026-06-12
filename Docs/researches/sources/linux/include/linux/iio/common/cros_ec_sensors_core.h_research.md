# Research: sources/linux/include/linux/iio/common/cros_ec_sensors_core.h

## Purpose
This header defines the shared ChromeOS Embedded Controller sensor core used by multiple IIO motion sensor drivers.

## Important APIs/Data Structures
It defines axis indices, EC sample size, `cros_ec_sensors_capture_t`, and `struct cros_ec_sensors_core_state`. The state holds EC command objects, motion sense request/response data, sensor type, range/calibration/sign data, aligned sample storage, data-read callback, FIFO maximum event count, and available frequencies. APIs cover LPC and command reads, core init/register, IRQ capture, pushing data, host command dispatch, raw/available/write helpers, PM ops, and ext-info arrays.

## Control Flow
Probe initializes core state, selects a read callback, registers IIO channels, and optionally hooks a trigger capture path. Reads serialize EC commands with `cmd_lock`; triggered capture fills samples and pushes timestamped data.

## Dependencies
It includes IIO, IRQ return, and ChromeOS EC command/protocol/sensorhub platform data headers.

## Integration Points
ChromeOS EC accelerometer, gyroscope, light, and other motion sensor drivers share this core for EC communication, IIO registration, triggered capture, calibration, and power management.

## Risks
EC command serialization is required to avoid overlapping requests. Sample alignment and channel ordering must match IIO scan definitions. Resume must reapply range updates. FIFO size/frequency data must reflect EC capabilities.

## Test/Build Signals
Build ChromeOS EC IIO sensor drivers. Runtime signals include EC command reads, LPC fallback, triggered capture, calibration ext-info, available frequency reads, range writes, and suspend/resume behavior.
