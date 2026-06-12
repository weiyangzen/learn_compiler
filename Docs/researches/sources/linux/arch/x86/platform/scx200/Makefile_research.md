# Research: sources/linux/arch/x86/platform/scx200/Makefile

## Purpose
This Makefile controls build composition for National Semiconductor SCx200 support.

## Important APIs/Data Structures
- `obj-$(CONFIG_SCx200) += scx200.o` creates the aggregate target.
- `scx200-y += scx200_32.o` defines the object list contributing to that aggregate.

## Control Flow
- Enabling `CONFIG_SCx200` links `scx200_32.o` into the built object `scx200.o`.

## Dependencies
- Depends on the SCx200 Kconfig symbol.

## Integration Points
- Kbuild linkage point for `scx200_32.c`.

## Risks
- None beyond standard build selection behavior.

## Test/Build Signals
- Presence of the aggregate object in the build is the main signal.
