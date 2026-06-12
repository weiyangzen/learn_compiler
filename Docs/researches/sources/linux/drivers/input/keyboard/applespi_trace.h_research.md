# Research: sources/linux/drivers/input/keyboard/applespi_trace.h

## Purpose
This header declares ftrace tracepoints for Apple SPI keyboard/touchpad packet debugging. It records raw command/read/status buffers and ACPI GPE receipt metadata without changing driver behavior.

## Important APIs/Data Structures
- `DECLARE_EVENT_CLASS(dump_message_template)`: common trace event class carrying `enum applespi_evt_type`, `enum applespi_pkt_type`, buffer length, and a dynamic byte array copy.
- `DEFINE_DUMP_MESSAGE_EVENT(...)`: generates events for touchpad init commands, backlight commands, Caps Lock commands, keyboard data, touchpad data, unknown data, and bad CRC packets.
- `TRACE_EVENT(applespi_irq_received)`: records GPE/IRQ receipt with event and packet type fields.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` direct trace generation back to this local header path.

## Control Flow
At compile time, this file is included normally by users and once with `CREATE_TRACE_POINTS` from `applespi.c`. At runtime, `applespi.c` calls generated trace functions before/after SPI writes, on reads, on CRC failures, and in the ACPI GPE handler.

## Dependencies
- Includes `<linux/types.h>`, `<linux/tracepoint.h>`, and local `applespi.h`.
- Requires the kernel tracing infrastructure and correct relative `TRACE_INCLUDE_PATH`.

## Integration Points
- Supports Apple SPI driver diagnostics through tracefs/ftrace.
- Shares enum values from `applespi.h` and uses generated symbols called by `applespi_get_trace_fun()` and direct `trace_applespi_*()` calls in `applespi.c`.

## Risks
- Trace events copy arbitrary packet-length byte arrays; callers must pass valid buffers and lengths.
- The symbolic print only names packet type, not event type, so consumers must inspect fields rather than relying solely on formatted text.
- Any rename or path movement must update `TRACE_INCLUDE_PATH` or trace generation will fail.

## Test/Build Signals
- `CREATE_TRACE_POINTS` in `applespi.c` plus a successful kernel build confirms tracepoint generation.
- Runtime validation can enable the `applespi:*` trace events and confirm GPE, write, status, read, and CRC events appear during keyboard/touchpad activity.
