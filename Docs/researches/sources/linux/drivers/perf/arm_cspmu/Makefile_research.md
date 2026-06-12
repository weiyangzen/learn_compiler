# Research: sources/linux/drivers/perf/arm_cspmu/Makefile

## Purpose
This Makefile wires CoreSight PMU architecture source files to the Kconfig symbols in `arm_cspmu/Kconfig`.

## Important APIs/Data Structures
The base object is `arm_cspmu_module.o`, composed from `arm_cspmu.o`. Vendor backend objects are `nvidia_cspmu.o` and `ampere_cspmu.o`. The object names correspond directly to the modules requested by the generic driver's `module_name` fields.

## Control Flow
When `CONFIG_ARM_CORESIGHT_PMU_ARCH_SYSTEM_PMU` is enabled, Kbuild builds `arm_cspmu_module.o`. When NVIDIA or Ampere vendor config symbols are enabled, Kbuild also builds the respective backend object. The generic driver can request those backend modules at runtime by name if the PMIIDR implementer matches and backend callbacks are not registered yet.

## Dependencies
This file depends on the Kconfig symbols defined in the same directory and on the source files `arm_cspmu.c`, `nvidia_cspmu.c`, and `ampere_cspmu.c`.

## Integration Points
The Makefile is the build integration point for the vendor registration architecture. Its module output names must remain aligned with the `module_name` strings in `arm_cspmu.c`: `nvidia_cspmu` and `ampere_cspmu`.

## Risks
Renaming objects or changing module composition without updating `module_name` would break deferred vendor backend loading. Adding new implementation backends requires both a Kconfig symbol and an object entry here, plus a matching entry in the generic driver's implementer table.

## Test/Build Signals
Build signals are the presence of `arm_cspmu_module`, `nvidia_cspmu`, and `ampere_cspmu` objects/modules under the expected config combinations. Runtime backend loading should show the vendor module registering before matching PMUs complete probe.
