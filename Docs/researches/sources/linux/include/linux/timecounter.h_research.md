# Research: sources/linux/include/linux/timecounter.h

## Purpose
Defines the cyclecounter/timecounter abstraction for converting wrapping hardware cycle counters into monotonically increasing nanoseconds.

## Important APIs/Data Structures
`struct cyclecounter` provides a read callback, mask, multiplier, and shift. `struct timecounter` stores the cyclecounter, last cycle, accumulated nanoseconds, fractional mask, and fractional remainder. Helpers include `CYCLECOUNTER_MASK()`, `cyclecounter_cyc2ns()`, `timecounter_adjtime()`, `timecounter_init()`, `timecounter_read()`, `cc_cyc2ns_backwards()`, and `timecounter_cyc2time()`.

## Control Flow
Drivers initialize a timecounter with a prepared cyclecounter and starting timestamp. Regular reads compute masked cycle deltas and accumulate nanoseconds. Timestamp conversion compares a captured cycle value against the last cycle and handles past values within half the wrap interval.

## Dependencies
The header depends on kernel integer types and driver-supplied locking around hardware reads.

## Integration Points
PTP, networking timestamping, clocksource-adjacent drivers, and hardware timestamp consumers use this abstraction for device counters.

## Risks
Users must read often enough to avoid ambiguous wraparound. Mult/shift/fraction values must match hardware frequency. Locking is explicitly left to implementers.

## Test/Build Signals
Tests should simulate counter wrap, backward timestamp conversion, fractional accumulation, time adjustment, and different counter widths from `CYCLECOUNTER_MASK()`.
