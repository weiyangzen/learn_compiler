# Research: sources/linux/arch/mips/lantiq/falcon/Makefile

## Purpose
- Defines the Falcon-specific Lantiq subdirectory object list.

## Important APIs/Data Structures
- `obj-y := prom.o reset.o sysctrl.o` is the complete build surface.

## Control Flow
- Kbuild always links Falcon SoC detection, reboot control, and system-control/clock setup whenever the Falcon subtree is selected.

## Dependencies
- Reached from the parent Lantiq Makefile only when `CONFIG_SOC_FALCON` is enabled.

## Integration Points
- This file is the build-time switch that turns Falcon from a Kconfig symbol into concrete platform init code.

## Risks
- Because the object list is tiny, any omission immediately removes a critical bring-up path such as reset or sysctrl handling.

## Test/Build Signals
- The object list is the build signal.
- Runtime confirmation is successful Falcon SoC detection, system-control mapping, and reboot-path registration.
