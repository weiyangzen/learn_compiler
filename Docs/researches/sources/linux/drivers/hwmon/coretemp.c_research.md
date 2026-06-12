# Research: sources/linux/drivers/hwmon/coretemp.c

## Purpose
This x86 hwmon driver exposes Intel digital thermal sensor readings for CPU packages and cores. It creates per-die platform devices, registers hwmon devices as CPUs come online, reads MSRs for temperature and limits, and handles CPU hotplug by adding/removing or retargeting sysfs attributes.

## Important APIs and Data Structures
`struct temp_data` represents package or core temperature data, including cached temperature, TjMax, target CPU, MSR selector, generated attributes, and update mutex. `struct platform_data` tracks one physical package/die hwmon device, package id, core data array, IDA allocation, package temp data, and online CPU mask.

Key functions include `get_tjmax()`, `adjust_tjmax()`, `get_ttarget()`, `create_core_attrs()`, `create_core_data()`, `coretemp_cpu_online()`, `coretemp_cpu_offline()`, `coretemp_init()`, and `coretemp_exit()`.

## Control Flow
Module init checks for Intel CPUs with digital thermal sensor support, allocates one platform device per logical package/die zone, and registers a dynamic CPU hotplug state. When a CPU comes online, the driver verifies thermal sensor support and microcode errata, registers the hwmon device for the package if needed, adds package temperature if supported, and creates one core attribute set per physical core rather than per SMT sibling.

Sysfs reads obtain labels, critical alarm bit, TjMax, thermal target, or current temperature. Temperature reads refresh once per second, read `IA32_THERM_STATUS` or `IA32_PACKAGE_THERM_STATUS`, and compute absolute temperature as `TjMax - delta`. Offline handling removes core data for the last sibling, retargets remaining attributes to an online sibling, and unregisters the hwmon device when the package has no online CPUs.

## Dependencies
The driver depends on x86 CPU feature matching, topology helpers, CPU hotplug, MSR access on target CPUs, PCI host bridge lookup for older TjMax quirks, hwmon/sysfs APIs, IDA, cpumasks, and housekeeping CPU filtering.

## Integration Points
It registers hwmon devices named `coretemp` under per-zone platform devices and creates classic sysfs attributes (`tempN_input`, `tempN_label`, `tempN_crit`, `tempN_crit_alarm`, optional `tempN_max`). It integrates with CPU hotplug instead of static probe, so sensor availability follows online CPUs.

## Risks
Older CPU TjMax heuristics may be inaccurate, and the `tjmax` module parameter can override only fallback paths. MSR reads may fail under virtualization or restricted environments. CPU hotplug retargeting must keep sysfs attributes pointed at an online sibling. Hardcoded `NUM_REAL_CORES` is a temporary upper bound.

The local source contains apparent compile hazards: duplicated `dev_warn()` in `adjust_tjmax()`, duplicate `struct temp_data *tdata;` in `create_core_data()`, use of nonstandard `kzalloc_obj(s)` helpers in this snapshot, and missing semicolons after `module_init(coretemp_init)` and `module_exit(coretemp_exit)`.

## Test/Build Signals
Build should cover x86-only MSR/topology dependencies and CPU hotplug registration. Runtime validation should include package/core attribute creation, SMT sibling online/offline retargeting, package removal on last CPU offline, TjMax fallback tables, forced TjMax parameter, and behavior when MSR access fails.
