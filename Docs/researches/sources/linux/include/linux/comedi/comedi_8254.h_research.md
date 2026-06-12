# Research: sources/linux/include/linux/comedi/comedi_8254.h

## Purpose
This header declares generic COMEDI support for Intel 8254-compatible timer/counter blocks.

## Important APIs/Data Structures
Macros define common oscillator base periods, I/O access sizes, counter/control register offsets, control-word fields, and `I8254_MAX_COUNT`. `struct comedi_8254` stores register I/O callback state, oscillator period, current and next divisors, clock/gate sources, busy flags, and an optional instruction-config callback. APIs cover status, read/write, mode/load, pacer enable, divisor conversion/update, busy marking, subdevice initialization, and I/O/MMIO allocation.

## Control Flow
A driver allocates an 8254 helper for port I/O or MMIO, configures counters and modes, converts nanosecond timing requests to divisors, loads counters, and optionally attaches the helper to a COMEDI subdevice.

## Dependencies
It depends on kernel types, errno/error-pointer helpers, `CONFIG_HAS_IOPORT`, and COMEDI device/subdevice/instruction declarations.

## Integration Points
It integrates timer hardware with COMEDI acquisition pacing and counter subdevices.

## Risks
I/O-port allocation returns `ERR_PTR(-ENXIO)` when port I/O is unavailable. Register shift/access-size must match board wiring. Counter zero maps to `0x10000`, so divisor handling must preserve 8254 semantics.

## Test/Build Signals
Build signals include compilation with and without `CONFIG_HAS_IOPORT`. Runtime signals include valid counter reads/status, correct pacer periods, and expected behavior from IO/MMIO allocation helpers.
