# Research: sources/linux/tools/testing/selftests/timers/freq-step.c

## Purpose
Measures whether monotonic time frequency follows controlled `adjtimex` frequency steps with acceptable precision and standard deviation.

## Important APIs/Data Structures
Defines `struct sample`, globals for bases and precision, helpers `diff_timespec`, `get_sample`, `reset_ntp_error`, `set_frequency`, `regress`, `run_test`, and `init_test`.

## Control Flow
Main initializes timing precision, applies frequency base and step values, collects sampled monotonic/raw readings, performs linear regression, and checks measured slope/intercept against tight error thresholds before resetting NTP error/frequency state.

## Dependencies
Depends on `adjtimex`, high-resolution clocks, math library, stable scheduling, and privileges to alter frequency.

## Integration Points
Timer selftest for timekeeping frequency correctness; grouped with other destructive timing tests because it adjusts global clock discipline.

## Risks
Thresholds are tight and can be noisy under virtualization or high load. Global timekeeping state must be restored after failures.

## Test/Build Signals
Build via timers Makefile with `-lm`. Runtime signal is printed calibration/check results and kselftest exit.
