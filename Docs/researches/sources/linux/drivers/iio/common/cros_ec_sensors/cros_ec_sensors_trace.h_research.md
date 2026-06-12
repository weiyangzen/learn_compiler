# Research: sources/linux/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.h

## Purpose
This header declares the ChromeOS EC motion-sense trace event used by the IIO sensor core to log EC host-command transactions.

## Important APIs/Data Structures
`TRACE_EVENT(cros_ec_motion_host_cmd, ...)` records command ID, sensor ID, command data, command transfer return value, and response return field. `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` point trace generation back to this driver directory.

## Control Flow
When tracing is enabled and `trace_cros_ec_motion_host_cmd()` is called, the fast-assign block snapshots fields from `ec_params_motion_sense` and `ec_response_motion_sense`, then the print format uses `MOTIONSENSE_CMDS` symbolic decoding.

## Dependencies
It depends on Linux tracepoint infrastructure and ChromeOS EC command/protocol headers. It is included once normally and once through `trace/define_trace.h` generation mechanics.

## Integration Points
`cros_ec_sensors_core.c` includes this header for the trace call, and `cros_ec_sensors_trace.c` instantiates it. The trace system name is `cros_ec`.

## Risks
The trace event assumes the command data layout matches `sensor_odr` fields for sensor ID/data/return, so traces for other subcommands may show generic or misleading field interpretations. Include path definitions must remain correct relative to the kernel trace build.

## Test/Build Signals
Build should complete trace generation without duplicate-definition errors. Runtime validation is the presence of the trace event and sensible output during EC motion-sense commands.
