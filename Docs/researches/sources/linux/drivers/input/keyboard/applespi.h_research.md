# Research: sources/linux/drivers/input/keyboard/applespi.h

## Purpose
This small local header defines the Apple SPI trace classification enums shared by the driver implementation and tracepoint declarations.

## Important APIs/Data Structures
- `enum applespi_evt_type`: bitmask-like event categories for touchpad init commands, backlight commands, Caps Lock commands, keyboard reads, touchpad reads, unknown reads, IRQ receipt, and CRC failures.
- `enum applespi_pkt_type`: packet direction/class labels `PT_READ`, `PT_WRITE`, and `PT_STATUS`.

## Control Flow
There is no executable flow in this header. The enums are consumed by `applespi.c` when choosing trace functions and by `applespi_trace.h` when formatting trace events.

## Dependencies
- Uses `BIT()` but does not include a bitops header itself; current inclusion works because includers provide the macro before using the enum constants.

## Integration Points
- Included directly by `applespi.c` and `applespi_trace.h`.
- Forms the ABI-like vocabulary for in-kernel ftrace event payloads in the Apple SPI keyboard/touchpad driver.

## Risks
- Adding or renumbering enum bits can break trace filtering/interpretation if user tooling expects the current event type values.
- The header depends on includer context for `BIT()`, so it is not fully standalone.

## Test/Build Signals
- Successful compilation of `applespi.c` and tracepoint generation from `applespi_trace.h` verifies that enum definitions and includer-provided macros remain compatible.
