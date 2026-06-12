# Research: sources/linux/drivers/iio/imu/bno055/bno055_ser_trace.h

## Purpose
This header declares tracepoints used to debug the BNO055 serial transport protocol.

## Important APIs/Data Structures
- `TRACE_SYSTEM bno055_ser` names the trace subsystem.
- `TRACE_EVENT(send_chunk)` records transmitted serial chunks.
- `TRACE_EVENT(cmd_retry)` records retried read/write commands and retry count.
- `TRACE_EVENT(write_reg)` records register write address and first value byte.
- `TRACE_EVENT(read_reg)` records register read address and length.
- `TRACE_EVENT(recv)` records bytes received by the serdev callback.
- `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE bno055_ser_trace` support `define_trace.h` generation from the local directory.

## Control Flow
The header has no normal control flow. It expands into tracepoint declarations when included normally and into definitions when included by `bno055_ser_trace.c` with `CREATE_TRACE_POINTS`.

## Dependencies
- Depends on `<linux/tracepoint.h>` and the kernel trace-event macro system.
- The serial core includes it for trace call prototypes.

## Integration Points
- Used by `bno055_ser_core.c` to instrument TX chunks, RX packets, command retries, and regmap-level reads/writes.
- The Makefile provides `-I$(src)` so trace generation can find this header.

## Risks
- Dynamic arrays copy raw serial bytes; trace consumers should treat data as protocol diagnostics, not sanitized sensor values.
- Trace format changes can break user scripts relying on event names or fields.

## Test/Build Signals
- Build with `CONFIG_TRACING=y` and ensure generated trace files compile.
- Runtime signal is visible `bno055_ser:*` events in tracefs when the serial driver is active.
