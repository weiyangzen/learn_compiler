# Research: sources/linux/arch/x86/events/amd/Makefile

## Purpose
Selects the AMD-specific x86 perf PMU backend objects, including core PMU support, branch sampling, power reporting, IBS, uncore, and optional IOMMU PMU support.

## Important APIs/Data Structures
Important selections are `core.o lbr.o` under `CONFIG_CPU_SUP_AMD`, `brs.o` under `CONFIG_PERF_EVENTS_AMD_BRS`, `power.o`, `ibs.o` when a local APIC exists, `amd-uncore.o` for uncore support, and `iommu.o` when `CONFIG_AMD_IOMMU` is set.

## Control Flow
Kbuild expands the object list according to AMD-related perf and platform configuration symbols. It also defines `amd-uncore-objs := uncore.o` to build the uncore driver as a composite object.

## Dependencies
Depends on the x86 perf subsystem, AMD CPU support, local-APIC availability for IBS interrupts, and optional AMD IOMMU support. The selected implementation files in this directory supply the actual PMU logic.

## Integration Points
This is the AMD vendor-level build switchboard sitting underneath `events/Makefile`. It determines which AMD PMU capabilities become visible at runtime.

## Risks
The main risk is configuration skew, especially around optional features like IBS, BRS, and IOMMU PMU support that have their own hardware prerequisites. Wrong selection here usually manifests as missing PMUs or unresolved symbols.

## Test/Build Signals
Signals are the expected object list under various AMD configs and successful linkage of the composite uncore object. Runtime signals are matching AMD perf PMU devices and event groups exposed to user space.
