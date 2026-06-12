# Research: sources/linux/include/trace/events/i2c.h

## Purpose
`i2c.h` defines I2C master transfer tracepoints for write, read, reply, and transfer result events.

## Important APIs/data structures
- `TRACE_SYSTEM` is `i2c`.
- Trace events: `i2c_write`, `i2c_read`, `i2c_reply`, `i2c_result`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Events record adapter number, message number, address, flags, length, dynamic buffers, and final transfer return count/status.

## Control flow
I2C core emits events before outgoing writes/reads, after read replies, and after the complete transfer returns.

## Dependencies
- Direct includes: `linux/i2c.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/i2c.h` for `struct i2c_msg` and `linux/tracepoint.h`; uses `TRACE_EVENT_FN` hooks for enable/disable behavior.

## Integration points
Integrated with I2C core transfer paths so bus transactions can be decoded through tracing tools.

## Risks
Buffer payloads may contain device data and can be high-volume; trace consumers must interpret flags and message numbering correctly.

## Test/build signals
Build signal is I2C tracepoint prototype matching; runtime signal is `events/i2c/*` during adapter transfers.
