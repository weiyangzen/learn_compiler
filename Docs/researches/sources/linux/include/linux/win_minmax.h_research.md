# Research: sources/linux/include/linux/win_minmax.h

## Purpose
This header defines a windowed min/max tracker used to maintain running extrema over a time window. It stores a small set of samples and declares update functions for running minimum and maximum tracking.

## Important APIs/data structures
- `struct minmax_sample` stores measurement time `t` and value `v`.
- `struct minmax` stores three samples, enough for the Nichols windowed tracking algorithm.
- `minmax_get()` returns the current best value.
- `minmax_reset()` initializes all three samples to the same time/value.
- `minmax_running_max()` and `minmax_running_min()` update the tracker for a new measurement and window.

## Control flow
Callers reset the tracker to a known sample, then feed time/value measurements through the running min or max function. The implementation maintains candidate samples so the first sample remains the current extremum while still aging out values outside the configured window.

## Dependencies
The header depends only on kernel integer types from `linux/types.h`. The algorithm implementation lives outside the header.

## Integration points
Networking congestion control and other performance code can use this compact tracker to monitor windowed min/max values without storing every sample.

## Risks
Time values are `u32`, so callers must use compatible wraparound semantics. Values larger than the intended measurement domain are not constrained here. Mixing min and max update calls on the same `struct minmax` would corrupt the expected tracker meaning.

## Test/build signals
Build signals are straightforward include and link coverage for the two update functions. Runtime signals include correct extrema under increasing, decreasing, oscillating, and wraparound time sequences.
