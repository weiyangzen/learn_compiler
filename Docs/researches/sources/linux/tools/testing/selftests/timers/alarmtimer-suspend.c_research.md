# Research: sources/linux/tools/testing/selftests/timers/alarmtimer-suspend.c

## Purpose
Tests alarmtimer and RTC wakeup behavior across suspend/resume cycles.

## Important APIs/Data Structures
Uses POSIX timers on `CLOCK_REALTIME_ALARM` and `CLOCK_BOOTTIME_ALARM`, signal handler `sigalarm`, `system("echo mem > /sys/power/state")`, and latency threshold constants.

## Control Flow
For each alarm clock, main arms a periodic absolute timer, observes five normal alarms, then repeatedly requests system suspend while expecting alarms to wake the system with acceptable latency.

## Dependencies
Depends on alarm timers, RTC wake capability, writable `/sys/power/state`, privilege to suspend, and realtime library linkage.

## Integration Points
Timer selftest for suspend-capable systems; not suitable for generic unattended CI without power-management control.

## Risks
It actively suspends the machine and can disrupt test infrastructure. Unsupported alarm clocks break out of the loop rather than separately skipping all cases.

## Test/Build Signals
Build via timers Makefile. Runtime pass/fail is based on alarm latency and final kselftest exit.
