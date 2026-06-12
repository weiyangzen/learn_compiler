# Research: sources/linux/tools/testing/selftests/timers/set-tz.c

## Purpose
This privileged test validates that `settimeofday(NULL, timezone)` accepts valid `tz_minuteswest` values, rejects out-of-range values, and preserves/restores the initial timezone setting.

## Important APIs and Data Structures
The helper API is `set_tz(min, dst)`, `get_tz_min()`, and `get_tz_dst()`, all wrapping `settimeofday()` or `gettimeofday()` with `struct timezone`.

## Control Flow
`main()` captures the current minutes-west and DST fields, iterates valid offsets from -15 hours to +15 hours in 30-minute steps, reads each value back, tests four invalid bounds, restores the original timezone, and exits pass or fail.

## Dependencies
It depends on legacy timezone arguments to `settimeofday`/`gettimeofday`, permission to change system timezone state, and kselftest helpers.

## Integration Points
The file is a timers/timekeeping ABI selftest for kernel validation of timezone bounds.

## Risks
It mutates global timezone state and relies on the old timezone ABI, so it should not run concurrently with tests or tools expecting stable timezone settings. Failure paths restore the saved value before exit.

## Test/Build Signals
Success prints `[OK]` for valid round-trips and invalid rejection. Any unexpected readback or accepted invalid value prints details, restores the original setting, and exits fail.
