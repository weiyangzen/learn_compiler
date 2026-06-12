# Research: sources/linux/tools/power/cpupower/utils/helpers/sysfs.h

## Purpose
This header declares cpupower sysfs helper functions and constants for CPU and cpuidle access.

## Important APIs/Data Structures
It defines `PATH_TO_CPU` as `/sys/devices/system/cpu/`, `MAX_LINE_LEN` as 255, and `SYSFS_PATH_MAX` as 255. It declares generic sysfs reading, CPU online detection, cpuidle state existence/read/write-derived APIs, cpuidle driver/governor getters, and scheduler setting stubs.

## Control Flow
There is no runtime flow in the header. It defines the contract implemented by `sysfs.c` and consumed by command modules.

## Dependencies
The prototypes use `size_t`, so including code must have a definition available through prior standard headers. The API is Linux sysfs-specific.

## Integration Points
Included by cpufreq/cpuidle commands, generic info/set commands, and helper modules that need CPU online or cpuidle metadata.

## Risks
The fixed path and line limits are shared by all callers and can constrain future sysfs names or values. The header exposes scheduler helper prototypes whose implementation currently returns unsupported.

## Test/Build Signals
A successful build confirms that all consumers include needed standard headers before using these prototypes. Runtime verification happens through `idle-info`, `idle-set`, and CPU online filtering in other commands.
