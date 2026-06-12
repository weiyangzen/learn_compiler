# Research: sources/linux/drivers/platform/x86/intel/ifs/Kconfig

## Purpose
This Kconfig file exposes Intel In Field Scan support for selected Intel CPUs. The feature lets administrators load Intel-provided scan images and run low-level CPU validation tests.

## Important APIs/Data Structures
The sole symbol is `INTEL_IFS`, a tristate option depending on x86, Intel CPU support, 64-bit, and SMP. The help text documents the module name `intel_ifs`.

## Control Flow
When enabled, the parent Intel Makefile enters the `ifs/` subdirectory and the local Makefile builds `core.o`, `load.o`, `runtest.o`, and `sysfs.o` into `intel_ifs`.

## Dependencies
The dependencies reflect IFS hardware and implementation assumptions: Intel-specific CPU capability MSRs, 64-bit execution, and SMP core/thread coordination.

## Integration Points
The symbol maps to the IFS misc-device module and sysfs control surfaces under `/sys/devices/virtual/misc/intel_ifs_<n>/`.

## Risks
IFS tests can stall tested cores for long intervals, so enabling the driver exposes powerful diagnostic controls to administrators. Unsupported hardware is filtered at runtime in `core.c`, not at Kconfig granularity.

## Test/Build Signals
Expected build output is `intel_ifs.ko` or built-in objects. Runtime availability depends on matching CPU IDs and integrity capability MSRs.
