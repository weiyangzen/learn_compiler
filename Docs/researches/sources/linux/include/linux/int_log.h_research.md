# Research: sources/linux/include/linux/int_log.h

## Purpose
Declares integer logarithm helpers for fixed-point or integer-only calculations.

## Important APIs/Data Structures
Provides two fixed-point helper prototypes: `intlog2(u32 value)` and `intlog10(u32 value)`. Both return the logarithm scaled by `1 << 24`; the comments document how callers can adjust inputs to represent rational values without floating point.

Representative prototypes/inlines: `extern unsigned int intlog2(u32 value);`; `extern unsigned int intlog10(u32 value);`.

## Control Flow
Callers pass a nonzero integer value and receive a scaled logarithmic approximation. The implementation is external to this header; this file defines the calling convention and the fixed-point scale expected by callers.

## Dependencies
- Direct includes: `linux/types.h`.

## Integration Points
Used by kernel subsystems needing deterministic integer math without libm/floating point.

## Risks
The comments require `value != 0`, so callers must guard zero before calling. The fixed `1 << 24` scale is part of the contract; interpreting the result as an unscaled integer would produce large, incorrect values.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
