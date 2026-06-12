# Research: sources/linux/drivers/hwtracing/intel_th/Makefile

## Purpose
This Makefile maps Intel Trace Hub Kconfig symbols to kernel objects and module composition.

## Important APIs/Data Structures
Object mappings include `intel_th.o` from `core.o`, optional `debug.o`, `intel_th_pci.o` from `pci.o`, `intel_th_acpi.o` from `acpi.o`, `intel_th_gth.o` from `gth.o`, `intel_th_sth.o` from `sth.o`, `intel_th_msu.o` from `msu.o`, `intel_th_pti.o` from `pti.o`, and `intel_th_msu_sink.o` from `msu-sink.o`.

## Control Flow
Kbuild includes each object when its corresponding `CONFIG_INTEL_TH*` symbol is enabled. `intel_th-y` always includes common core code for `CONFIG_INTEL_TH`, and `intel_th-$(CONFIG_INTEL_TH_DEBUG)` conditionally adds debug support into the same object.

## Dependencies
Dependencies are expressed in `Kconfig`; this Makefile assumes the selected configs are valid and only controls object aggregation. It depends on standard kernel Kbuild syntax for `obj-*` and composite object variables.

## Integration Points
The Makefile is the build integration point between Intel TH configuration symbols and source files. It ensures glue drivers and subdevices are built as separate modules or built-in objects according to their tristate selections.

## Risks
Mismatched object names or config symbols would silently omit drivers or break builds. `intel_th_msu_sink.o` is tied to `CONFIG_INTEL_TH_MSU`, so MSU sink support is built whenever MSU is selected; separating that behavior would require Kconfig and Makefile changes.

## Test/Build Signals
Build signals include successful compilation with `INTEL_TH=y/m`, each suboption toggled individually, `INTEL_TH_DEBUG` adding `debug.o`, and module names matching expected driver aliases such as `intel_th_acpi`.
