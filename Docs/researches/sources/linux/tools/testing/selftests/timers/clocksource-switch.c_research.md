# Research: sources/linux/tools/testing/selftests/timers/clocksource-switch.c

## Purpose
Stress-tests clocksource switching while running core timer consistency checks.

## Important APIs/Data Structures
Uses sysfs clocksource files, `get_clocksources`, `get_cur_clocksource`, `change_clocksource`, `run_tests`, and `system` calls for timing tests.

## Control Flow
Main reads available clocksources, remembers the current one, loops through alternatives, writes each as current clocksource, runs selected timer tests for a requested duration, then restores the original clocksource.

## Dependencies
Depends on writable `/sys/devices/system/clocksource/clocksource0/current_clocksource`, available clocksources, root privileges, and adjacent timer test binaries.

## Integration Points
Extended timer validation for kernel clocksource implementations and transitions.

## Risks
Changing clocksources is system-wide and can destabilize timing-sensitive workloads. The parser assumes sysfs line formatting and fixed name lengths.

## Test/Build Signals
Build via timers Makefile. Runtime signal is successful switch/test/restore sequence and child test exit status.
