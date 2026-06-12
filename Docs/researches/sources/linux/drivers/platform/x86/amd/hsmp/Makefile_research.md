# Research: sources/linux/drivers/platform/x86/amd/hsmp/Makefile

## Purpose
This Makefile builds the AMD HSMP common layer and selected probing front ends.

## Important APIs/Data Structures
`hsmp_common.o` is built from `hsmp.o` and optionally `hwmon.o`. `amd_hsmp.o` is built from `plat.o`. `hsmp_acpi.o` is built from `acpi.o`.

## Control Flow
kbuild includes the common object when `CONFIG_AMD_HSMP` is selected, appends hwmon support when `CONFIG_HWMON` is enabled, and builds either or both front-end modules based on `CONFIG_AMD_HSMP_PLAT` and `CONFIG_AMD_HSMP_ACPI`.

## Dependencies
It depends on Kconfig selecting the common object when any front end is enabled and on exported symbols from `hsmp_common` being available to front-end modules.

## Integration Points
It connects the HSMP Kconfig symbols to module outputs used by platform and ACPI probing, while keeping mailbox logic shared.

## Risks
Namespace exports must match module imports in the front ends. Optional `hwmon.o` means callers must tolerate stubbed `hsmp_create_sensor` when HWMON is disabled.

## Test/Build Signals
Build should be checked with both front ends as modules, common built-in/front-end module combinations as allowed by Kconfig, and HWMON toggled.
