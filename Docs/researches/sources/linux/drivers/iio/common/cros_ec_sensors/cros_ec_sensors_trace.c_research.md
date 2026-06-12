# Research: sources/linux/drivers/iio/common/cros_ec_sensors/cros_ec_sensors_trace.c

## Purpose
This file instantiates tracepoints for ChromeOS EC IIO sensor commands. It defines symbolic names for motion-sense subcommands and includes the trace header with `CREATE_TRACE_POINTS`.

## Important APIs/Data Structures
`MOTIONSENSE_CMDS` is a macro list mapping `MOTIONSENSE_CMD_*` constants to printable names through `TRACE_SYMBOL()`. Including `cros_ec_sensors_trace.h` with `CREATE_TRACE_POINTS` emits the tracepoint implementation.

## Control Flow
There is no runtime control flow beyond tracepoint registration by the kernel trace infrastructure. The common core calls `trace_cros_ec_motion_host_cmd()` after EC command transfers.

## Dependencies
It depends on `cros_ec_sensors_trace.h` and motion-sense command constants from ChromeOS EC platform headers.

## Integration Points
This object is linked into `cros-ec-sensors-core.o` by the directory Makefile. Trace output is used by `cros_ec_motion_send_host_cmd()` to debug host commands.

## Risks
The command list is manually generated and can drift from `cros_ec_commands.h`, causing unknown or stale symbolic names in traces. It must stay linked with the core object that references the tracepoint.

## Test/Build Signals
Build with the ChromeOS EC sensor core should create the tracepoint without unresolved symbols. Runtime validation is enabling the `cros_ec:cros_ec_motion_host_cmd` trace event and observing command names during sensor reads/writes.
