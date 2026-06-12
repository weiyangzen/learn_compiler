# Research: sources/linux/drivers/net/can/cc770/Makefile

## Purpose
This Makefile maps CC770 Kconfig symbols to the shared CC770 core object and optional ISA/platform wrapper objects.

## Important APIs/data structures
The kbuild assignments are `obj-$(CONFIG_CAN_CC770) += cc770.o`, `obj-$(CONFIG_CAN_CC770_ISA) += cc770_isa.o`, and `obj-$(CONFIG_CAN_CC770_PLATFORM) += cc770_platform.o`.

## Control flow
When the family symbol is enabled, kbuild builds the common `cc770.o`. Bus-specific objects are added only when their Kconfig symbols are selected.

## Dependencies
The file depends on Kconfig ensuring `CAN_CC770_ISA` and `CAN_CC770_PLATFORM` are only offered when the core family is enabled and platform capabilities are available. It also depends on source files with matching names in the same directory.

## Integration points
The top-level CAN Makefile descends into this directory with `obj-$(CONFIG_CAN_CC770) += cc770/`. This file completes the object selection for the CC770 family.

## Risks
If a wrapper needs symbols from `cc770.o`, the top-level descent must continue to be tied to the core symbol. Stale object names or missing sources would produce build failures only in the affected configurations.

## Test/build signals
Build with `CONFIG_CAN_CC770`, `CONFIG_CAN_CC770_ISA`, and `CONFIG_CAN_CC770_PLATFORM` in module and built-in combinations. Compile-test coverage should include architectures with and without `HAS_IOPORT` to validate Kconfig gating.
