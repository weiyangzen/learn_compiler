# Research: sources/linux/include/linux/linear_range.h

## Purpose
`linear_range.h` declares helpers for mapping between selector values and linearly stepped physical values, commonly used for regulator voltages, currents, and similar register fields.

## Important APIs/Data Structures
`struct linear_range` stores minimum value, minimum selector, maximum selector, and step. `LINEAR_RANGE()` and `LINEAR_RANGE_IDX()` build table entries. APIs count values in a range or array, get the maximum value, convert selector to value, find low/high selectors for a requested value, clamp/select within a range, and perform selector searches across arrays.

## Control Flow
Callers define one or more linear ranges and use helper functions to translate register selectors to physical values or choose selector values that satisfy a requested physical value. Array variants scan multiple ranges.

## Dependencies
The header includes `linux/types.h` for integer and boolean types.

## Integration Points
Regulator, power, LED, clock, and other hardware drivers can use these helpers when hardware encodes values as contiguous selector ranges with fixed steps.

## Risks
Range definitions must be ordered and non-overlapping when array helpers expect deterministic selection. Step zero, selector underflow, or values outside all ranges must be handled by implementation and callers. Unit consistency is caller-defined and not encoded in the type.

## Test/Build Signals
Unit-style tests should cover exact selector/value conversions, below/above range requests, low versus high selector choice, multi-range arrays, zero-step rejection if implemented, and boundary selectors.
