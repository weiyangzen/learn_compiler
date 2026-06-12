# Research: sources/linux/include/linux/cnt32_to_63.h

## Purpose
This header provides a macro for extending a monotonically increasing 32-bit counter into a 63-bit value using state kept in a local variable.

## Important APIs/Data Structures
The primary API is `cnt32_to_63(cnt_lo)`. It uses endian-dependent layout assumptions and internal high/low state to detect wraparound and synthesize a wider counter.

## Control Flow
Callers repeatedly pass the current low 32-bit counter value. The macro compares it with saved state, updates the high portion when wraparound is detected, and returns a widened count with one bit reserved to avoid signed overflow issues.

## Dependencies
The implementation depends on endian macros such as `__LITTLE_ENDIAN`, fixed-width integer types, and compiler support for the macro's statement-expression style.

## Integration Points
It is used by timer or counter drivers that expose only a 32-bit hardware counter but need a wider monotonic software value.

## Risks
The technique assumes polling frequently enough not to miss more than one wrap interval. It is stateful at the expansion site, so concurrency and multiple counters require careful separation. Endianness handling must match the target architecture.

## Test/Build Signals
Build signal is successful compilation on the target endian architecture. Runtime signals include monotonic extended values across 32-bit wrap and no regressions under expected polling intervals.
