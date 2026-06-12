# Research: sources/linux/arch/x86/kernel/acpi/Makefile

## Purpose
Declares the build composition of the x86 ACPI subdirectory, including boot, sleep, APEI, CPPC, MADT wakeup, and cstate support objects.

## Important APIs/Data Structures
As a Makefile, its substantive interface is the set of `obj-$(CONFIG_...)` and `obj-y` assignments, especially `obj-$(CONFIG_ACPI_APEI) += apei.o` in this subset.

## Control Flow
Kbuild conditionally includes ACPI implementation files based on selected config symbols such as `CONFIG_ACPI`, `CONFIG_ACPI_SLEEP`, `CONFIG_ACPI_APEI`, and `CONFIG_ACPI_CPPC_LIB`.

## Dependencies
Depends on the global Kbuild system and the ACPI source files listed here, including `apei.c` from the current work item.

## Integration Points
Integrates the x86 ACPI feature set into the architecture build and makes APEI support appear only when the corresponding config is enabled.

## Risks
A wrong dependency line can drop APEI or sleep support from the image even when the config is enabled, or cause build failures by compiling code under the wrong conditions.

## Test/Build Signals
Primary build signal is successful conditional compilation of the ACPI subtree. Runtime signal is presence of the expected ACPI subsystems in configured kernels.
