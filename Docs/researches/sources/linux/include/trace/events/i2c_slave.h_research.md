# Research: sources/linux/include/trace/events/i2c_slave.h

## Purpose
`i2c_slave.h` defines I2C slave-mode tracepoint coverage for slave callback events.

## Important APIs/data structures
- `TRACE_SYSTEM` is `i2c_slave`.
- Trace events: `i2c_slave`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- Maps `enum i2c_slave_event` values through `TRACE_DEFINE_ENUM()` and records adapter, return code, address, buffer length, event type, and one data byte.

## Control flow
I2C slave framework emits the tracepoint when read/write requested, processed, received, or stopped events occur.

## Dependencies
- Direct includes: `linux/i2c.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/i2c.h` and `linux/tracepoint.h`; depends on slave callback event constants.

## Integration points
Used by I2C slave controller/client drivers to debug host interactions with a Linux I2C slave endpoint.

## Risks
Only a single byte of buffer data is captured; longer payload interpretation requires external correlation.

## Test/build signals
Build validates enum names and callback prototypes; runtime signal is `events/i2c_slave/i2c_slave` during slave-mode traffic.
