# Research: sources/linux/tools/testing/selftests/timers/change_skew.c

## Purpose
Meta-test that changes system frequency skew and runs other timer tests under each skew setting.

## Important APIs/Data Structures
Uses `change_skew_test`, `struct timex`, `ADJ_FREQUENCY`, `adjtimex`, and `system` calls to `./raw_skew`, `./inconsistency-check`, and `./nanosleep`.

## Control Flow
Main saves/resets frequency state, iterates selected ppm values, applies each frequency adjustment, runs the dependent tests, accumulates failures, and restores frequency to zero at the end.

## Dependencies
Depends on adjacent binaries being present in the current directory, privilege for `adjtimex`, and absence of conflicting time synchronization services.

## Integration Points
Listed as a destructive extended timer test because it modifies global kernel timekeeping parameters.

## Risks
Failure or interruption can leave frequency state altered until cleanup runs. `system` call failures are aggregated but the test does not deeply diagnose which child check failed.

## Test/Build Signals
Build via timers Makefile as an extended/destructive test. Runtime signal is child test exit status plus final kselftest pass/fail.
