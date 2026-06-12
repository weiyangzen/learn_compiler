# Research: sources/linux/kernel/time/timecounter.c

## Purpose
`timecounter.c` implements a small accumulator that turns an underlying cycle counter into monotonically accumulated nanoseconds. It is used by drivers and subsystems that have a hardware `cyclecounter` and need stable nanosecond timestamps across counter wrap.

## Important APIs/Data Structures
- `timecounter_init(struct timecounter *tc, struct cyclecounter *cc, u64 start_tstamp)`: binds a timecounter to a cyclecounter and initializes the nanosecond base.
- `timecounter_read(struct timecounter *tc)`: returns the accumulated nanoseconds and updates internal state.
- `timecounter_read_delta()`: private helper that reads the hardware counter, computes masked cycle delta, converts cycles to nanoseconds, and advances `cycle_last`.
- `struct timecounter`: stores `cc`, `cycle_last`, accumulated `nsec`, conversion `mask`, and fractional remainder `frac`.
- `struct cyclecounter`: supplies `read()`, `mask`, `shift`, and conversion parameters used by `cyclecounter_cyc2ns()`.

## Control Flow
Initialization reads the current cycle value through `cc->read()`, records the start timestamp, prepares a fractional mask from `cc->shift`, and clears the fractional remainder. Each read computes `(cycle_now - cycle_last) & cc->mask` so a single wrap is handled correctly, converts the delta to nanoseconds while preserving fractional state, updates `cycle_last`, adds the offset to `tc->nsec`, and returns the new total.

## Dependencies
The file depends on `<linux/timecounter.h>` and exports both public functions with GPL-only symbols. Conversion is delegated to `cyclecounter_cyc2ns()`.

## Integration Points
- Hardware timestamping and PTP-style users can use this as a generic cycle-to-time bridge.
- Correctness depends on the device driver's `cyclecounter.read()` implementation and mask/mult/shift configuration.
- Callers are responsible for serialization if a `struct timecounter` can be read from multiple contexts.

## Risks
- The code only handles at most one underlying cycle-counter wrap between reads; callers must poll often enough for the hardware width/frequency.
- The first delta read after improper initialization is undefined by the helper contract.
- No locking is performed here, so concurrent readers can corrupt `cycle_last`, `frac`, or `nsec`.

## Test/Build Signals
- Build users need `CONFIG` coverage that includes `timecounter` consumers.
- Unit-style tests should simulate cycle increments, wraparound below and above one wrap, fractional conversion carry, and concurrent-read exclusion in callers.
- Driver tests should verify the timecounter is read more frequently than the hardware wrap interval.
