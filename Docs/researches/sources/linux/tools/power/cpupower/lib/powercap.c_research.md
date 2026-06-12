# Research: sources/linux/tools/power/cpupower/lib/powercap.c

## Purpose
This file implements the cpupower powercap/RAPL access layer. It discovers the intel-rapl hierarchy under `/sys/devices/virtual/powercap`, reads zone metadata and counters, and exposes a tree-walking API for commands and monitors that need package/domain power or energy information.

## Important APIs/Data Structures
The public functions include `powercap_get_enabled`, `powercap_get_driver`, `powercap_init_zones`, `powercap_read_zone`, `powercap_walk_zones`, `powercap_get_energy_uj`, `powercap_get_power_uw`, `powercap_get_max_energy_range_uj`, `powercap_get_max_power_range_uw`, and per-zone enabled helpers. The central data object is `struct powercap_zone`, declared in `powercap.h`, with sysfs-relative names, display names, parent/children links, depth, and capability bits.

## Control Flow
Initialization first checks `/sys/devices/virtual/powercap/intel-rapl/enabled`; if enabled, it allocates a root zone with `intel-rapl/intel-rapl:0` and recursively scans child directories named `intel-rapl:*`. During each scan it reads the zone `name`, probes energy and power files to set capability flags, links children into a bounded child array, and recurses until the hierarchy limit is reached. Counter access builds a sysfs path from the zone name and the requested file table entry, then parses the numeric value.

## Dependencies
It depends on POSIX file and directory APIs (`open`, `read`, `stat`, `opendir`, `readdir`, `fstatat`), libc allocation/string conversion, and the constants/types in `powercap.h`. It is hardwired to Linux powercap sysfs and specifically to the `intel-rapl` implementation.

## Integration Points
`powercap-info.c` uses this library to print the powercap domain tree. `idle_monitor/rapl_monitor.c` uses it to register RAPL energy zones as monitor counters. The header exports the API to cpupower utilities.

## Risks
Several path builds use `strcat` and fixed-size buffers, with only one explicit path length check in `powercap_zone_get_enabled`. `powercap_set_enabled` and `powercap_zone_set_enabled` are stubs that return success without changing sysfs state. `powercap_get_driver` assigns `driver = ""` locally on failure, which does not clear the caller's buffer. Recursive discovery is bounded but leaks already allocated zones on later failures. Directory probing first calls `stat(dent->d_name)` relative to the process CWD, then falls back to `fstatat`, so the first result can be misleading but is mostly recovered.

## Test/Build Signals
Useful build signals are successful compilation of cpupower with the powercap library and no missing `powercap_*` symbols. Runtime checks require systems with `/sys/devices/virtual/powercap/intel-rapl`; `cpupower powercap-info` and `cpupower monitor -m RAPL` are the behavioral smoke tests. Edge tests should cover disabled powercap, absent RAPL, deep hierarchies, many children, and missing counter files.
