# Research: sources/linux/drivers/platform/x86/amd/hfi/Kconfig

## Purpose
This Kconfig file exposes the AMD Heterogeneous Core Hardware Feedback Interface driver.

## Important APIs/Data Structures
The single symbol is `AMD_HFI`, a bool depending on ACPI, AMD CPU support, and `SCHED_MC_PRIO`. Its help text describes runtime hardware feedback for heterogeneous CPU core performance and efficiency capabilities.

## Control Flow
Kconfig selection controls whether `amd_hfi.o` is built by the local Makefile. Because it is a bool, this driver is built-in only when selected.

## Dependencies
Dependencies reflect its use of ACPI/PCCT data, AMD CPU feature checks, and scheduler ITMT or multicore priority hooks.

## Integration Points
The symbol is sourced from the parent AMD platform Kconfig and consumed by `amd/hfi/Makefile`.

## Risks
If scheduler or CPU-feature dependencies are incomplete, the driver could build without required symbols or appear on systems that cannot provide HFI data.

## Test/Build Signals
Test signals are Kconfig visibility and compile checks with `SCHED_MC_PRIO`, ACPI, and AMD CPU support enabled or disabled.
