# Research: sources/linux/sound/hda/controllers/Makefile

## Purpose
This Makefile maps HD-audio controller Kconfig symbols to their controller-specific module objects and supplies include paths needed by the controller sources.

## Important APIs/Data Structures
- `snd-hda-intel-y := intel.o`
- `snd-hda-tegra-y := tegra.o`
- `snd-hda-cix-ipbloq-y := cix-ipbloq.o`
- `snd-hda-acpi-y := acpi.o`
- `subdir-ccflags-y += -I$(src)/../common` lets controller sources include shared common headers such as `hda_controller.h`.
- `CFLAGS_intel.o := -I$(src)` supports local trace include resolution for `intel_trace.h`.

## Control Flow
The file has build-system control flow only. Each `obj-$(CONFIG_...)` line includes the module target when the matching Kconfig symbol is enabled. The per-object and subdirectory include flags are applied by kbuild when compiling the controller sources.

## Dependencies
The Makefile depends on the symbols defined in `controllers/Kconfig`. Its sources rely on shared common HDA controller headers under `../common`, and the Intel source additionally depends on its local trace header path.

## Integration Points
This file is the bridge between controller configuration and compiled controller objects. Its object names match the modules described in Kconfig help text, so user-visible module names remain consistent with build outputs.

## Risks
Missing `../common` include flags would break all controller sources that include `hda_controller.h`. Removing the Intel-specific include flag would break tracepoint header inclusion because `intel.c` defines tracepoints from `intel_trace.h`. Object name drift would change module names and potentially break userspace module loading expectations.

## Test/Build Signals
Successful builds of `snd-hda-intel.o`, `snd-hda-tegra.o`, `snd-hda-cix-ipbloq.o`, and `snd-hda-acpi.o` are the main signal. Trace generation for `intel.o` is a useful specific check because it verifies `CFLAGS_intel.o` and `TRACE_INCLUDE_PATH` cooperate correctly.
