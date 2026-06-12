# Research: sources/linux/drivers/net/can/Makefile

## Purpose
This Makefile maps top-level CAN Kconfig symbols to built-in objects, modules, and subdirectories under `drivers/net/can`.

## Important APIs/data structures
The file uses standard kbuild `obj-$(CONFIG_...) += ...` assignments. It always descends into shared or family subdirectories through `obj-y += dev/ esd/ rcar/ rockchip/ spi/ usb/ softing/`, while individual drivers and families are conditional on their configuration symbols.

## Control flow
Kbuild evaluates the unconditional subdirectories first, then conditionally adds virtual drivers, serial line-discipline directories, platform drivers such as `at91_can.o` and `bxcan.o`, controller-family directories such as `c_can/`, `cc770/`, `m_can/`, `sja1000/`, and standalone CAN drivers. If `CONFIG_CAN_DEBUG_DEVICES` is enabled, `subdir-ccflags` adds `-DDEBUG` for CAN driver compilation.

## Dependencies
This file depends on Kconfig ensuring symbols are valid and that selected directories provide their own Makefiles. It also depends on object names matching source files, such as `can327.o` from `can327.c` and `bxcan.o` from `bxcan.c`.

## Integration points
The Makefile is the build bridge from `drivers/net/can/Kconfig` to the actual driver sources. It delegates family-specific builds to subdirectory Makefiles, including the listed `c_can/Makefile` and `cc770/Makefile`.

## Risks
Unconditional descent into subdirectories requires those subdirectories to remain safe when all contained driver symbols are disabled. A stale object mapping causes silent loss of driver build coverage or link failures. Debug flags apply broadly to CAN subdirectory builds, so debug-only code paths must not change behavior unexpectedly.

## Test/build signals
Useful signals are `make drivers/net/can/`, `allmodconfig`, minimal CAN-disabled builds, and configs toggling each listed symbol. Module names should match Kconfig help text where documented.
