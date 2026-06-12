# Research: sources/linux/include/linux/iio/common/inv_sensors_timestamp.h

## Purpose
This header defines timestamp estimation state and APIs for InvenSense-style sensors.

## Important APIs/Data Structures
`struct inv_sensors_timestamp_chip` describes chip clock period and jitter. Interval and accumulator structs track measured periods and drift. `struct inv_sensors_timestamp` stores chip parameters, ODR, interrupt timestamps, sample count, and an interval queue. APIs initialize the state, update/apply ODR, handle interrupts, pop timestamps, and reset state.

## Control Flow
Drivers initialize timestamp state with chip timing data, update ODR when sampling frequency changes, notify the helper on each interrupt, and pop timestamps for buffered samples. Reset clears accumulated state when synchronization is lost.

## Dependencies
It relies on kernel integer types and timing conventions used by IIO sensor drivers.

## Integration Points
InvenSense IMU drivers use this helper to attach stable timestamps to FIFO or interrupt-driven samples where hardware timestamps are absent or limited.

## Risks
Incorrect ODR updates or missed interrupts can accumulate timestamp drift. Jitter and chip period parameters must match hardware. Reset must be used after discontinuities.

## Test/Build Signals
Build InvenSense IIO drivers. Runtime signals include steady sample intervals, ODR change behavior, interrupt burst handling, FIFO timestamp monotonicity, and reset after overflow.
