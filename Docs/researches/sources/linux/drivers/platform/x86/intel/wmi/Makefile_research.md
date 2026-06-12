# Research: sources/linux/drivers/platform/x86/intel/wmi/Makefile

## Purpose
This Makefile maps Intel WMI Kconfig symbols to concrete module objects.

## Important APIs/data structures
It defines `intel-wmi-sbl-fw-update-y := sbl-fw-update.o` and `intel-wmi-thunderbolt-y := thunderbolt.o`, then gates the final module objects with `obj-$(CONFIG_INTEL_WMI_SBL_FW_UPDATE)` and `obj-$(CONFIG_INTEL_WMI_THUNDERBOLT)`.

## Control flow
Kbuild includes each composite object only when the corresponding Kconfig symbol is enabled. Each composite currently contains a single source file.

## Dependencies
The file depends on the sibling Kconfig symbols and on the source files `sbl-fw-update.c` and `thunderbolt.c`.

## Integration points
It is part of the platform/x86 Intel WMI build subtree and defines the module names documented in Kconfig.

## Risks
The Makefile is simple; the main risk is symbol/object-name drift if Kconfig help or source filenames change without matching edits here.

## Test/build signals
Expected build outputs are `intel-wmi-sbl-fw-update.o` and/or `intel-wmi-thunderbolt.o` when their configs are set.
