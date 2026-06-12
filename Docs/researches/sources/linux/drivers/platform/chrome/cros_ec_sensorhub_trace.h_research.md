# Research: sources/linux/drivers/platform/chrome/cros_ec_sensorhub_trace.h

## Purpose

This header declares tracepoints used by the ChromeOS EC sensorhub FIFO implementation. The events expose timestamp conversion inputs/outputs, delivered sensor data timing, and median-filter state so developers can debug sensor latency and timestamp quality.

## Important APIs/Data Structures

- `TRACE_EVENT(cros_ec_sensorhub_timestamp)` records EC sample timestamp, EC FIFO timestamp, AP FIFO timestamp, computed current timestamp, current AP time, and delta.
- `TRACE_EVENT(cros_ec_sensorhub_data)` records sensor number plus FIFO/current timing fields for delivered samples.
- `TRACE_EVENT(cros_ec_sensorhub_filter)` records timestamp-filter `dx`, `dy`, `median_m`, `median_error`, history length, and offset values from `struct cros_ec_sensors_ts_filter_state`.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` are set for trace generation.

## Control Flow

- `cros_ec_sensorhub_ring.c` defines `CREATE_TRACE_POINTS` before including this header, causing tracepoint definitions to be generated there.
- Runtime calls such as `trace_cros_ec_sensorhub_timestamp()`, `trace_cros_ec_sensorhub_data()`, and `trace_cros_ec_sensorhub_filter()` are emitted during FIFO event processing and filter updates.
- The trace macros create disabled-by-default static tracepoints that become active through kernel tracing infrastructure.

## Dependencies

- Linux tracepoint infrastructure.
- `<linux/platform_data/cros_ec_sensorhub.h>` for timestamp filter state definitions.
- Inclusion from exactly one C file with `CREATE_TRACE_POINTS` to instantiate the tracepoints.

## Integration Points

- The trace system name is `cros_ec`, shared with core Chrome EC tracepoints.
- Sensorhub FIFO code uses these tracepoints to correlate EC timestamps, AP timestamps, and filter behavior.
- Kernel tracing tools such as ftrace or tracefs can subscribe to these events.

## Risks

- Trace format fields are diagnostic ABI for tracing users; changing names or print formats can break scripts.
- The filter event dereferences the supplied state pointer in the fast-assign block, so callers must pass a valid initialized state.
- Because the trace system name overlaps with other EC tracepoints, event names must remain distinct.

## Test/Build Signals

- Build signal is successful trace generation when `cros_ec_sensorhub_ring.c` includes this header with `CREATE_TRACE_POINTS`.
- Runtime signal is the presence of `cros_ec_sensorhub_timestamp`, `cros_ec_sensorhub_data`, and `cros_ec_sensorhub_filter` under tracefs events for `cros_ec`.
