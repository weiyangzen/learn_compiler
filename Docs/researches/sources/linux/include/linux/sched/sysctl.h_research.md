# Research: sources/linux/include/linux/sched/sysctl.h

## Purpose
Defines scheduler-related sysctl constants and exported variables for hung-task timeout, tunable scaling, and NUMA balancing mode.

## Important APIs/Data Structures
Exports or stubs `sysctl_hung_task_timeout_secs`, defines `enum sched_tunable_scaling`, `NUMA_BALANCING_DISABLED`, `NUMA_BALANCING_NORMAL`, `NUMA_BALANCING_MEMORY_TIERING`, and exports or defines `sysctl_numa_balancing_mode`.

## Control Flow
Configured builds expose mutable sysctl-backed globals; disabled builds define constant zero substitutes so call sites avoid ifdefs.

## Dependencies
Includes `linux/types.h`; depends on `CONFIG_DETECT_HUNG_TASK` and `CONFIG_NUMA_BALANCING`.

## Integration Points
Used by hung-task detection, block code, scheduler tunables, and NUMA balancing controls.

## Risks
Disabled config constants are not storage and cannot be assigned. Sysctl values affect global scheduling/MM behavior and need validation in implementation code.

## Test/Build Signals
Build with hung-task and NUMA balancing options on/off. Runtime signals include sysctl read/write tests and NUMA balancing mode behavior.
