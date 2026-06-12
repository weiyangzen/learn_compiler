# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/rapl_monitor.c

## Purpose
This x86-only monitor exposes RAPL energy consumption zones as cpupower monitor counters by using the powercap library.

## Important APIs/Data Structures
The exported monitor is `rapl_monitor`. It uses `rapl_zones` as cstate-style counter descriptors, `rapl_zones_pt` to retain matching `struct powercap_zone *` pointers, and previous/current energy arrays. `MAX_RAPL_ZONES` limits registration to ten energy-capable zones.

## Control Flow
Registration checks for a powercap driver, verifies global powercap enabled state, initializes the RAPL zone tree, walks it, and creates one monitor state for every zone with `has_energy_uj`. Start samples `energy_uj` for each zone. Stop samples again and tracks the largest delta. Count callbacks report current minus previous microjoules.

## Dependencies
It depends on x86 compilation, the powercap library, monitor framework types, and sysfs RAPL availability. It does not require root according to its monitor flag.

## Integration Points
`idle_monitors.def` registers it for x86. It shares discovery code with `powercap-info.c` and appears in `cpupower monitor -l` as `RAPL` when available.

## Risks
`powercap_count_zones` prints debug-like sysfs names and return codes to stdout, which can pollute monitor output. Zone names are copied into fixed `CSTATE_NAME_LEN` fields and may truncate heavily. Energy wraparound is not handled despite reading max energy range elsewhere. The root zone tree is not freed.

## Test/Build Signals
Runtime tests need RAPL-capable systems with powercap enabled. Verify `cpupower monitor -m RAPL`, absence on non-RAPL systems, behavior with more than ten energy zones, energy counter wraparound, and stdout cleanliness during registration.
