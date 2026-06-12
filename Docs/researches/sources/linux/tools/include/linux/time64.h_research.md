# Research: sources/linux/tools/include/linux/time64.h

## Purpose

`time64.h` supplies common time-unit constants for tools code using Linux naming. It avoids repeated literal conversions between seconds, milliseconds, microseconds, nanoseconds, and femtoseconds.

## Important APIs/Data Structures

The file defines `MSEC_PER_SEC`, `USEC_PER_MSEC`, `NSEC_PER_USEC`, `NSEC_PER_MSEC`, `USEC_PER_SEC`, `NSEC_PER_SEC`, and `FSEC_PER_SEC`. The femtosecond constant uses `LL` width.

## Control Flow

There is no control flow. The constants are compile-time integer literals.

## Dependencies

The header has no includes or external dependencies.

## Integration Points

It integrates time conversion code across tools, perf timestamps, interval calculations, and kernel-derived helper code that expects these macro names.

## Risks

The macros are constants only; they do not prevent overflow in caller arithmetic. Converting large durations to nanoseconds or femtoseconds requires appropriate destination widths.

## Test/Build Signals

Signals include compile success and arithmetic tests or static assertions for expected relationships such as `NSEC_PER_SEC == USEC_PER_SEC * NSEC_PER_USEC`.
