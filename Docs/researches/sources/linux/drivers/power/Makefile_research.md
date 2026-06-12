# Research: sources/linux/drivers/power/Makefile

## Purpose
Routes top-level power-driver build output into the reset, sequencing, and supply subdirectories according to their Kconfig symbols.

## Important APIs/Data Structures
The build rules are `obj-$(CONFIG_POWER_RESET) += reset/`, `obj-$(CONFIG_POWER_SEQUENCING) += sequencing/`, and `obj-$(CONFIG_POWER_SUPPLY) += supply/`. There are no C APIs; the important structure is the Kbuild object directory mapping.

## Control Flow
During the kernel build, Kbuild expands enabled symbols and descends only into selected subdirectories. Disabled subsystems contribute no objects from this Makefile.

## Dependencies
It depends on Kbuild semantics and on Kconfig symbols defined by the sourced power Kconfig files.

## Integration Points
This file integrates the top-level `drivers/power` directory with the reset, sequencing, and supply implementation trees. It must stay in step with `drivers/power/Kconfig`.

## Risks
A symbol mismatch would make a configured subsystem fail to build or cause unexpected directory traversal. Because this is directory-level routing, fine-grained object selection is delegated to subdirectory Makefiles.

## Test/Build Signals
Build signals are visible in verbose kernel builds: enabling each top-level symbol should descend into the corresponding directory. `make drivers/power/` with different configs is sufficient to catch stale directory names or symbol mismatches.
