# Research: sources/linux/tools/testing/selftests/timens/procfs.c

## Purpose
Validates procfs time-related views inside a time namespace, especially `/proc/uptime` and `/proc/stat` `btime`.

## Important APIs/Data Structures
Uses namespace fd globals, `switch_ns`, `init_namespaces`, parsers `read_proc_uptime` and `read_proc_stat_btime`, plus `check_uptime` and `check_stat_btime`.

## Control Flow
Main initializes parent/child time namespaces, sets monotonic/boottime offsets, switches namespaces, reads procfs values, and compares observed uptime and boot time against expected shifted values within bounded tolerances.

## Dependencies
Depends on `timens.h`, `log.h`, `/proc/self/ns/time*`, `/proc/uptime`, `/proc/stat`, and namespace permissions.

## Integration Points
Part of timens correctness coverage for procfs-visible kernel time accounting.

## Risks
String parsing of procfs files assumes current formats. Five-minute max test time and scheduling delay tolerances can mask or expose timing-sensitive behavior.

## Test/Build Signals
Build through timens Makefile. Runtime uses kselftest plan/results and exits fail on mismatch.
