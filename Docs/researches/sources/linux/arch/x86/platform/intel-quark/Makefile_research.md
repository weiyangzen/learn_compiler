# Research: sources/linux/arch/x86/platform/intel-quark/Makefile

## Purpose
This Makefile selects Intel Quark isolated-memory-region support objects for x86 builds.

## Important APIs/Data Structures
- `obj-$(CONFIG_INTEL_IMR) += imr.o` enables the IMR driver.
- `obj-$(CONFIG_DEBUG_IMR_SELFTEST) += imr_selftest.o` enables the optional self-test.

## Control Flow
- Kbuild links the IMR core and optional self-test into the kernel based on Kconfig.

## Dependencies
- Depends on Quark platform support, IOSF MBI access, and the relevant configuration symbols.

## Integration Points
- Build-time bridge between Kconfig and the Quark IMR implementation files.

## Risks
- Enabling the self-test on production kernels adds boot-time IMR mutation attempts, so it is intentionally separately gated.

## Test/Build Signals
- Object inclusion is visible directly from the enabled Kconfig symbols.
