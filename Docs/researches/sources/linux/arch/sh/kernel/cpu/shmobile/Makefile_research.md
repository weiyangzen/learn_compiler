# Research: sources/linux/arch/sh/kernel/cpu/shmobile/Makefile

## Purpose
Build selector for the SH Mobile CPU subdirectory. It decides whether power-management and cpuidle objects become part of the architecture image.

## Important APIs/Data Structures
- Build selectors: `obj-$(CONFIG_PM)	+= pm.o sleep.o`, `obj-$(CONFIG_CPU_IDLE)	+= cpuidle.o`

## Control Flow
GNU make evaluates the two obj-$(CONFIG_...) assignments. CONFIG_PM pulls in pm.o and sleep.o together, while CONFIG_CPU_IDLE independently enables cpuidle.o.

## Dependencies
- The file mostly depends on standard SH kernel headers and local static data.

## Integration Points
This file is the build-time integration point for the SH Mobile suspend and idle implementation. The pairing of pm.o with sleep.o is important because pm.c copies symbols from the assembly blob defined in sleep.S into on-chip RAM.

## Risks
The dependencies are small but tightly coupled. Building pm.o without sleep.o would break the symbol references to the sleep/resume blobs, and disabling CPU_IDLE removes the cpuidle registration path even if suspend is still available.

## Test/Build Signals
- The primary signal is object selection under different Kconfig combinations: CONFIG_PM should emit pm.o and sleep.o, and CONFIG_CPU_IDLE should emit cpuidle.o. Link failures around sh_mobile_sleep_* symbols are an immediate regression indicator.
