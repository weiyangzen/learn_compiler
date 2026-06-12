# Research: sources/linux/arch/x86/events/Kconfig

## Purpose
Declares the x86 performance-monitoring feature toggles for Intel uncore/RAPL/C-state support and AMD power, uncore, and Zen3 BRS support.

## Important APIs/Data Structures
Important config symbols are `PERF_EVENTS_INTEL_UNCORE`, `PERF_EVENTS_INTEL_RAPL`, `PERF_EVENTS_INTEL_CSTATE`, `PERF_EVENTS_AMD_POWER`, `PERF_EVENTS_AMD_UNCORE`, and `PERF_EVENTS_AMD_BRS`. Each option encodes dependency constraints and, for some, default enablement.

## Control Flow
Kconfig evaluates dependencies such as `PERF_EVENTS`, CPU vendor support, PCI, and `CPU_SUP_AMD/INTEL`, then exposes the options as booleans or tristates. The selected symbols later drive `obj-*` expansion in the x86 perf Makefiles.

## Dependencies
Depends on the global perf subsystem, CPU vendor support symbols, and PCI or local-APIC availability where required. Its selections directly control whether files like `amd/brs.c`, `amd/ibs.c`, or Intel uncore drivers are compiled.

## Integration Points
This menu is the configuration-layer front door for the architecture-specific x86 perf drivers. It wires user-visible Kconfig choices to the build files in `events/Makefile` and `events/amd/Makefile`.

## Risks
The main risk is dependency drift: if code grows new prerequisites but Kconfig is not updated, users can build combinations that compile poorly or fail at runtime. Default-`y` settings also affect kernel size and feature surface automatically.

## Test/Build Signals
Signals are correct menu visibility under different CPU/vendor configs and object selection matching chosen symbols. Runtime signals are the presence or absence of corresponding PMUs and perf events in sysfs and `perf list`.
