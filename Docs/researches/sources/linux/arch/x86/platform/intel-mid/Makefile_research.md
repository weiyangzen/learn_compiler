# Research: sources/linux/arch/x86/platform/intel-mid/Makefile

## Purpose
This Makefile controls compilation of Intel MID platform support sources for x86.

## Important APIs/Data Structures
- `obj-$(CONFIG_X86_INTEL_MID) += intel-mid.o pwr.o` ties the platform-setup logic and PWRMU driver to one Kconfig symbol.

## Control Flow
- When `CONFIG_X86_INTEL_MID` is enabled, both objects are built into the kernel.

## Dependencies
- Depends on the Intel MID Kconfig option and the PCI/platform infrastructure consumed by the C sources.

## Integration Points
- Serves as the build-time link between the MID platform symbol and the runtime setup plus power-management implementation.

## Risks
- Omitting either object would leave the platform only partially initialized, so they are intentionally built together.

## Test/Build Signals
- Build success with `CONFIG_X86_INTEL_MID=y` is the primary signal.
