# Research: sources/linux/tools/testing/selftests/powerpc/dscr/dscr_sysfs_thread_test.c

## Purpose
Tests DSCR sysfs default behavior while threads are active and reading per-thread DSCR state.

## Important APIs/Data Structures
Defines `test_thread_dscr`, `check_cpu_dscr_thread`, `dscr_sysfs_thread`, and `main`; uses pthreads and sysfs helpers from `dscr.h`.

## Control Flow
The test changes default DSCR values, creates threads to observe DSCR state, checks CPU defaults, and restores state.

## Dependencies
Depends on `dscr.h`, pthreads, CPU sysfs, and PowerPC DSCR SPR access.

## Integration Points
Bridges sysfs default testing with thread creation behavior to catch propagation issues.

## Risks
Thread timing and CPU migration can affect which default is observed. Like other DSCR sysfs tests, it mutates system-wide state.

## Test/Build Signals
Harness pass confirms expected thread/default values; failure labels identify mismatched reads or setup errors.
