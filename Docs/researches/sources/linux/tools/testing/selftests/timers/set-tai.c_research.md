# Research: sources/linux/tools/testing/selftests/timers/set-tai.c

## Purpose
This small privileged test verifies that the kernel accepts and reports TAI offsets through `adjtimex(ADJ_TAI)`.

## Important APIs and Data Structures
`set_tai()` writes `struct timex.modes = ADJ_TAI` and `constant = offset`; `get_tai()` performs a read-only `adjtimex()` and returns `tx.tai`. The loop tests offsets 1 through 60.

## Control Flow
`main()` prints the starting TAI offset, iterates all candidate offsets, sets each value, reads it back, fails on the first mismatch, and passes when all values round-trip.

## Dependencies
It depends on `adjtimex`, permission to change time discipline state, and kselftest exit helpers.

## Integration Points
The test is part of timers selftests and targets the kernel timekeeping TAI offset interface used by `CLOCK_TAI` consumers.

## Risks
It changes global TAI offset and does not restore the initial value, so it should be run in controlled selftest environments. Lack of privilege or time-management daemons may interfere.

## Test/Build Signals
Success prints `[OK]` and exits pass. A readback mismatch prints expected/got values and exits fail; syscall permission errors are reflected as mismatches or unchanged state.
