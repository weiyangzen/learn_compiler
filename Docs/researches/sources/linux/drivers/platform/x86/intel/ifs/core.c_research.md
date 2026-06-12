# Research: sources/linux/drivers/platform/x86/intel/ifs/core.c

## Purpose
This file is the IFS module entry point. It detects supported CPUs and integrity-test capabilities, creates misc devices for available test types, and tears them down at module exit.

## Important APIs/Data Structures
`ifs_cpu_ids` matches supported Intel VFM models and stores array-test generation. `ifs_devices[]` defines SAF, Array BIST, and SBAF devices with test capabilities, MSR sets, misc-device names, and sysfs attribute groups. Global `ifs_pkg_auth` tracks package-level firmware authentication.

## Control Flow
`ifs_init()` matches CPU IDs, reads `MSR_IA32_CORE_CAPS` and `MSR_INTEGRITY_CAPS`, allocates per-package authentication state, and registers a misc device for each capability bit present. On failure it deregisters any devices and frees `ifs_pkg_auth`. `ifs_exit()` calls the same cleanup.

## Dependencies
The file depends on x86 CPU matching, MSR access, topology package counts, miscdevice registration, and attribute groups provided by `sysfs.c`.

## Integration Points
Registered devices expose sysfs files through attribute groups declared in `ifs.h`. `load.c` and `runtest.c` consume per-device `ifs_data`, test capability, and MSR metadata through inline accessors.

## Risks
Runtime gating is strict but MSR-based; wrong capability interpretation could expose unsupported tests. `ifs_pkg_auth` is sized by `topology_max_packages()` and shared by firmware loading logic. Partial misc-device registration must be cleaned correctly on init failure.

## Test/Build Signals
Runtime signals are `intel_ifs_0`, `intel_ifs_1`, and/or `intel_ifs_2` misc devices depending on MSR capability bits. Build signals include successful resolution of `plat_ifs_groups`, `plat_ifs_array_groups`, and exported `ifs_pkg_auth`.
