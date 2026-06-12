# Research: sources/linux/tools/power/cpupower/utils/idle_monitor/idle_monitors.def

## Purpose
This definition file enumerates the idle monitor plug-ins compiled into cpupower monitor. It is included multiple times with different `DEF` macro definitions to create declarations and the runtime monitor pointer array.

## Important APIs/Data Structures
The entries are `amd_fam14h`, `intel_nhm`, `intel_snb`, `intel_hsw_ext`, `mperf`, `rapl`, and `cpuidle_sysfs`. The x86-specific entries are guarded by `#if defined(__i386__) || defined(__x86_64__)`; `cpuidle_sysfs` is always included.

## Control Flow
There is no direct control flow. When included by `idle_monitors.h`, it declares external monitor objects. When included by `cpupower-monitor.c`, it initializes `all_monitors[]` with addresses of those monitor objects.

## Dependencies
It depends on the including file defining `DEF(x)` appropriately. The x86 guard assumes architecture macros are visible during preprocessing.

## Integration Points
This file is the central registration list for all monitor modules in the work item. Adding a new monitor requires adding a `DEF(name)` entry and providing a `name_monitor` object with matching callbacks.

## Risks
Because it is a macro include file rather than a normal header, misuse without defining `DEF` will fail oddly. Ordering controls registration and output order, so changes can affect user-visible monitor selection and table layout.

## Test/Build Signals
Build failures catch missing monitor objects or mismatched names. `cpupower monitor -l` verifies which entries register on the current platform and confirms that `cpuidle_sysfs` remains available when hardware monitors do not.
