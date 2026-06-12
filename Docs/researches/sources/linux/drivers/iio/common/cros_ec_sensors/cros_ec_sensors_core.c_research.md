# Research: sources/linux/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_core.c

## Purpose
This file implements shared infrastructure for ChromeOS EC IIO sensor drivers. It centralizes host-command setup, frequency metadata, EC FIFO integration, triggered-buffer capture, shared-memory/host-command data reads, calibration/ext-info helpers, and resume behavior.

## Important APIs/Data Structures
Exported APIs include `cros_ec_sensors_core_init()`, `cros_ec_sensors_core_register()`, `cros_ec_motion_send_host_cmd()`, `cros_ec_sensors_read_lpc()`, `cros_ec_sensors_read_cmd()`, `cros_ec_sensors_capture()`, `cros_ec_sensors_core_read()`, `cros_ec_sensors_core_read_avail()`, `cros_ec_sensors_core_write()`, `cros_ec_sensors_push_data()`, ext-info arrays, and `cros_ec_sensors_pm_ops`. The central state is `struct cros_ec_sensors_core_state` from the public header.

## Control Flow
Core init allocates the EC command buffer, discovers motion-sense command version, queries sensor info for physical devices, computes frequency ranges, and configures either EC FIFO-backed kfifo buffers or software-triggered buffers. Core register registers the IIO device and optionally registers a sensorhub push-data callback. Read/write helpers issue `MOTIONSENSE_CMD_*` operations under the caller's lock.

## Dependencies
It depends on ChromeOS EC command/protocol/sensorhub APIs, IIO buffer/trigger/kfifo APIs, platform sensor data, tracepoints from `cros_ec_sensors_trace.h`, mutexes, and delay helpers.

## Integration Points
Concrete drivers in this directory call core init/register and use exported read/write/capture helpers. EC sensorhub push-data integration feeds FIFO events back into IIO buffers. Trace events expose host-command activity for debugging.

## Risks
Host command response sizing uses EC `max_response` and optional short response lengths; mismatches can corrupt command interpretation. Shared-memory LPC reads need busy/sample-id retry logic to avoid torn samples. FIFO timestamp conversion adjusts between boottime and the selected IIO clock.

## Test/Build Signals
Build with core enabled should export the expected GPL symbols and include tracepoint definitions. Runtime validation includes host-command traces, direct reads through both LPC and command paths, FIFO push data, software-trigger capture on non-FIFO systems, sample-frequency write/read, and resume restoring updated ranges.
