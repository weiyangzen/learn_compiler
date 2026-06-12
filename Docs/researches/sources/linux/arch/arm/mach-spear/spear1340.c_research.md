# Research: sources/linux/arch/arm/mach-spear/spear1340.c

## Purpose
This file registers the DT machine descriptor for SPEAr1340. It reuses the common SPEAr13xx mapping, timer, SMP, and restart logic, and adds only a simple cpufreq platform-device registration during machine init.

## Important APIs/Data Structures
The main elements are `spear1340_dt_init()`, the compatibility list `spear1340_dt_board_compat[]`, and the `DT_MACHINE_START(SPEAR1340_DT, ...)` descriptor. The init function registers a platform device named `"spear-cpufreq"`.

## Control Flow
There is very little local flow: DT matching activates the machine descriptor, map-IO and timer setup are delegated to shared family helpers, and machine init registers the cpufreq helper device.

## Dependencies
It depends on common SPEAr13xx infrastructure from `generic.h`, especially `spear13xx_map_io()`, `spear13xx_timer_init()`, `spear13xx_smp_ops`, and `spear_restart()`. It also assumes a matching cpufreq driver exists elsewhere in the kernel.

## Integration Points
This file is the SPEAr1340-specific entry point that binds the family-common code to the `"st,spear1340*"` DT identities. It complements `spear13xx.c` rather than duplicating its behavior.

## Risks
The file is simple, so risk is mainly omission if SPEAr1340 later needs unique mappings or workarounds. The cpufreq device registration is another weak coupling point because it succeeds independently of whether a driver later binds.

## Test/Build Signals
Build success through the machine descriptor and shared helper linkage is the main signal. Runtime validation is successful boot on SPEAr1340 DTs with the expected family-common features active.
