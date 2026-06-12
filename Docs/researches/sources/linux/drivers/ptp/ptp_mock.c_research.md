# Research: sources/linux/drivers/ptp/ptp_mock.c

## Purpose

This file implements a mock PTP hardware clock for virtual network devices. It provides a steerable PHC backed by `CLOCK_MONOTONIC_RAW` through a `cyclecounter` and `timecounter`, allowing drivers to expose PHC behavior without real timestamp hardware.

## Important APIs/Data Structures

- `struct mock_phc` contains the PTP clock info, registered clock pointer, `timecounter`, `cyclecounter`, and spinlock.
- `mock_phc_create()` allocates and registers a mock PHC, initializes the timecounter at zero, and schedules periodic refresh work.
- `mock_phc_destroy()` unregisters the PHC and frees the object.
- `mock_phc_index()` returns the registered PTP clock index for users that need to report a PHC index.
- `mock_phc_adjfine()`, `mock_phc_adjtime()`, `mock_phc_settime64()`, and `mock_phc_gettime64()` implement the PTP operation callbacks.

## Control Flow

- Creation allocates `struct mock_phc`, fills `ptp_clock_info`, initializes a 64-bit cyclecounter whose read function returns `ktime_get_raw_ns()`, initializes the timecounter, registers the PHC, and schedules auxiliary refresh work.
- Frequency adjustment converts scaled ppm into a cyclecounter multiplier adjustment and updates it under `phc->lock` after first reading the timecounter.
- Time adjustment and settime operate directly on the timecounter under the same spinlock.
- Auxiliary refresh calls `gettime64()` periodically to keep timecounter state fresh and avoid overflow constraints described by the comments.
- Destroy unregisters the PTP clock and frees memory.

## Dependencies

- PTP core APIs from `linux/ptp_clock_kernel.h`.
- Mock PHC public declarations from `linux/ptp_mock.h`.
- Timecounter/cyclecounter infrastructure from `linux/timecounter.h`.
- Raw monotonic time through `ktime_get_raw_ns()`.

## Integration Points

- Virtual network drivers can call `mock_phc_create()` and use `mock_phc_index()` when reporting timestamping capabilities.
- The exported functions are GPL symbols, so other kernel modules can create and destroy mock PHCs.
- Userspace sees a normal adjustable PHC, but it is synthetic and has no packet timestamp hardware behind it.

## Risks

- The clock starts at zero until set by userspace or a caller, which may surprise code expecting wall-clock-aligned PHC time.
- The maximum adjustment and refresh interval are chosen to avoid timecounter overflow; changing either requires recalculating the overflow bound.
- Spinlock-protected timecounter state must be read before multiplier changes so frequency adjustments do not introduce discontinuities.
- This is a mock device; tests that only use it may miss real hardware ordering, interrupt, and FIFO edge cases.

## Test/Build Signals

- Build signal: exported symbols should satisfy users of `linux/ptp_mock.h`.
- Runtime signal: creating a mock PHC should produce a `/dev/ptpN` device named `Mock-up PTP clock`.
- Operation signal: settime, adjtime, adjfine, and gettime should all succeed and reflect timecounter behavior.
- Refresh signal: the PTP worker should reschedule every `MOCK_PHC_REFRESH_INTERVAL`.
