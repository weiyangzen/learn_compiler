# Research: sources/linux/tools/testing/selftests/thermal/intel/workload_hint/workload_hint_test.c

## Purpose
Exercises Intel workload hint sysfs controls, including workload type selection, notification delay, and normal or slow hint enablement.

## Important APIs/Data Structures
Uses fixed sysfs attributes for notification delay, workload enable, slow-hint enable, and workload type index. Local state includes `workload_types`, `wlt_slow`, and selected enable attribute.

## Control Flow
Parses options, optionally updates delay, selects normal or slow enable path, writes workload type index values, enables notifications, waits/prints events, and disables the selected attribute in its signal/exit handler.

## Dependencies
Depends on the Intel workload hint sysfs hierarchy at PCI `0000:00:04.0`, signal delivery, file permissions, and x86-only build conditions.

## Integration Points
Integrated as `workload_hint_test` beside the power floor test; both target Intel thermal device sysfs ABIs.

## Risks
Hard-coded sysfs path and hardware-specific workload indexes limit portability. The test manipulates persistent sysfs state, so cleanup via signal handler is important.

## Test/Build Signals
Build signal is x86 compilation through the Makefile. Runtime signal is successful sysfs writes and observed workload hint notifications.
