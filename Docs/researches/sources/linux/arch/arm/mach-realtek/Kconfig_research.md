# Research: sources/linux/arch/arm/mach-realtek/Kconfig

## Purpose
Declares the ARM Realtek machine-family menu for RTD1195-class SoCs and selects the minimum shared infrastructure they need.

## Important APIs/Data Structures
- `menuconfig ARCH_REALTEK` is the only symbol defined here.
- The menu selects `ARM_GIC`, `ARM_GLOBAL_TIMER`, `CLKSRC_ARM_GLOBAL_TIMER_SCHED_CLOCK`, `GENERIC_IRQ_CHIP`, and `RESET_CONTROLLER`.

## Control Flow
This is purely declarative Kconfig logic. Enabling `ARCH_REALTEK` turns on the listed generic subsystems and permits the machine directory to contribute objects.

## Dependencies
Depends on `ARCH_MULTI_V7` and on the selected generic timer, IRQ, and reset-controller frameworks.

## Integration Points
Works with the local `Makefile` to compile `rtd1195.o`, and with the broader ARM machine-selection path to surface Realtek support in the build.

## Risks
Low complexity, but any missing select would appear later as a boot-time platform failure rather than a local Kconfig error.

## Test/Build Signals
The signal is that `ARCH_REALTEK` appears in configuration menus and triggers compilation of the Realtek machine object.
