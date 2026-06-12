# Research: sources/linux/tools/testing/selftests/timers/valid-adjtimex.c

## Purpose
This test validates accepted, clamped, and rejected `adjtimex`/`clock_adjtime` inputs for `ADJ_FREQUENCY` and `ADJ_SETOFFSET`.

## Important APIs and Data Structures
Important data arrays are `valid_freq`, `outofrange_freq`, and `invalid_freq`. Helpers include `clear_time_state()`, `validate_freq()`, `set_offset()`, `set_bad_offset()`, and `validate_set_offset()`. A local `clock_adjtime()` wrapper invokes `__NR_clock_adjtime` directly.

## Control Flow
`main()` first checks frequency behavior: valid fixed-point ppm values must set, out-of-range values must not persist, and 64-bit extreme longs must fail. It then applies valid positive and negative nanosecond/microsecond offsets and verifies malformed fractional fields are rejected.

## Dependencies
It depends on privileged time adjustment, `adjtimex`, `clock_adjtime(CLOCK_REALTIME)`, vDSO time constants, and kselftest helpers.

## Integration Points
It integrates with timers selftests as input validation coverage for the kernel time discipline ABI.

## Risks
The test intentionally changes system frequency and offset, so it can disturb wall time and time synchronization. Permission failures look like validation failures. It resets frequency to zero after frequency checks but offset changes affect the system clock.

## Test/Build Signals
Success prints `[OK]` for both `ADJ_FREQ` and `ADJ_SETOFFSET` and exits pass. Any invalid acceptance, valid rejection, or unexpected persisted frequency exits fail.
