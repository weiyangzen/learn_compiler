# Research: sources/linux/drivers/cpuidle/governors/Makefile

## Purpose
Defines which cpuidle governor implementation objects are built for the kernel.

## Important APIs/Data Structures
- `obj-$(CONFIG_CPU_IDLE_GOV_LADDER) += ladder.o`
- `obj-$(CONFIG_CPU_IDLE_GOV_MENU) += menu.o`
- `obj-$(CONFIG_CPU_IDLE_GOV_TEO) += teo.o`
- `obj-$(CONFIG_CPU_IDLE_GOV_HALTPOLL) += haltpoll.o`

## Control Flow
This file has no runtime flow. At build time, Kconfig selections determine which governor source files become part of the kernel image or modules.

## Dependencies
Depends on the corresponding `CONFIG_CPU_IDLE_GOV_*` symbols defined elsewhere in the kernel Kconfig tree.

## Integration Points
Connects the cpuidle governor implementations to Kbuild. Without these object rules, registration code in the individual governor files would never be compiled.

## Risks
Build-only risk: a missing or incorrect object assignment silently removes a governor from the kernel even if the code still exists. There is no default ordering logic here; ordering is determined by registration at runtime.

## Test/Build Signals
`make` output and produced objects are the main signals. Kernel configs toggling each `CONFIG_CPU_IDLE_GOV_*` option should add or remove the matching object from the build.
