# Research: sources/linux/tools/testing/selftests/timers/threadtest.c

## Purpose
This executable stresses `CLOCK_MONOTONIC` consistency across many threads by recording timestamp sequences and detecting backwards movement.

## Important APIs and Data Structures
Global synchronization uses `list_lock`, `print_lock`, `done`, `global_list`, and `listcount`. Worker modes are `shared_thread()`, which fills a protected global list, and `independent_thread()`, which fills a local list. `checklist()` scans adjacent timestamps and dumps failures.

## Control Flow
`main()` parses runtime, thread count, and independent mode options, starts up to 128 pthreads, waits for the requested duration, stops on detected inconsistency, joins all threads, and exits through kselftest.

## Dependencies
It depends on pthreads, `clock_gettime(CLOCK_MONOTONIC)`, wall-clock `time()` for duration control, and kselftest exit codes.

## Integration Points
It belongs to the timers selftest suite as concurrent monotonic-clock regression coverage, with shared-list mode stressing cross-CPU ordering and independent mode stressing clock_gettime contention.

## Risks
The comparison condition is narrow and assumes adjacent samples should not move backwards. Heavy scheduling, CPU hotplug, or platform clocksource defects can influence results. Thread creation failures are not explicitly checked.

## Test/Build Signals
Success prints `[OK]` after the runtime and exits pass. A detected backwards pair prints the timestamp list around the failure, marks done, and exits fail.
