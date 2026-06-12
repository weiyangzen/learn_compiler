# Research: sources/linux/drivers/cpufreq/Makefile

## Purpose
This Makefile translates cpufreq Kconfig selections into compiled objects. It defines the core framework objects, governor objects, generic drivers, architecture-specific drivers, trace-specific compiler flags, and a few link-order rules that matter for driver precedence.

## Important APIs/Data Structures
- `obj-$(CONFIG_CPU_FREQ) += cpufreq.o freq_table.o` is the root build rule for the cpufreq core.
- Governor selection is mapped through `obj-$(CONFIG_CPU_FREQ_GOV_*)`.
- Generic drivers are mapped from `CPUFREQ_DT`, `CPUFREQ_DT_RUST`, `CPUFREQ_DT_PLATDEV`, and `CPUFREQ_VIRT`.
- `amd_pstate-y := amd-pstate.o amd-pstate-trace.o` is a compound object definition rather than a simple single-object mapping.
- Architecture sections organize x86, ARM, PowerPC, and other-platform drivers.

## Control Flow
- The file starts by listing core cpufreq framework objects, then stats and governor objects.
- It next adds generic driver objects and a pair of trace-related `CFLAGS_*` definitions.
- The x86 section includes an explicit comment that link order matters; the listed object order encodes preference rules such as `powernow-k8` before `acpi-cpufreq` and SpeedStep before `p4-clockmod`.
- ARM, PowerPC, and “Other platform drivers” follow as grouped symbol-to-object mappings.
- There is no conditional shell logic here; GNU make expansion against selected `CONFIG_*` symbols determines the build graph.

## Dependencies
- Entirely driven by the Kconfig symbols defined in `Kconfig`, `Kconfig.arm`, `Kconfig.powerpc`, and `Kconfig.x86`.
- Depends on the kernel build system's `obj-*` conventions and multi-object target handling.
- Some objects need extra include paths, reflected in `CFLAGS_amd-pstate-trace.o` and `CFLAGS_powernv-cpufreq.o`.

## Integration Points
- This file is the build-time bridge from declarative Kconfig choices to actual source compilation in `drivers/cpufreq/`.
- The special `amd_pstate-y` aggregation integrates trace support into one logical module/object.
- The link-order comment is an integration point with runtime driver probing behavior, not just compilation.

## Risks
- Link order is semantically significant for some x86 drivers; casual reordering could change which driver binds on real systems.
- Kconfig/Makefile drift is a maintenance risk: adding a symbol in Kconfig without a corresponding `obj-*` line, or vice versa, would break expectations.
- Because many drivers are architecture-specific, cross-architecture compile coverage depends heavily on `COMPILE_TEST` choices elsewhere, not on this file.

## Test/Build Signals
- The primary signal is straightforward: the right objects appear in the build when the corresponding `CONFIG_*` symbols are enabled.
- The comment about x86 link order is itself a build signal that ordering has behavioral consequences and should be preserved.
- There are no runtime tests in the file; correctness is validated by successful kernel builds and expected driver binding behavior.
