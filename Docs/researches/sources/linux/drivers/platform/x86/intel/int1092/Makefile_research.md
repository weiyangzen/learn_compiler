# Research: sources/linux/drivers/platform/x86/intel/int1092/Makefile

## Purpose
This Makefile builds the Intel SAR INT1092 driver.

## Important APIs/Data Structures
It maps `obj-$(CONFIG_INTEL_SAR_INT1092)` directly to `intel_sar.o`.

## Control Flow
Kbuild compiles `intel_sar.c` when the local Kconfig symbol is enabled.

## Dependencies
Dependency enforcement is delegated to `int1092/Kconfig`. The source shares structure definitions with `intel_sar.h`.

## Integration Points
The parent Intel Makefile enters this subdirectory when `CONFIG_INTEL_SAR_INT1092` is enabled.

## Risks
There is one source file, so any future split would require updating this Makefile. No conditional objects exist for optional SAR features.

## Test/Build Signals
Successful targeted builds should produce `intel_sar.o` without unresolved references to declarations in `intel_sar.h`.
