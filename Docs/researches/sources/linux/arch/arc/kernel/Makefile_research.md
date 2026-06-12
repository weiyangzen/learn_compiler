# Research: sources/linux/arch/arc/kernel/Makefile

## Purpose
Selects the ARC kernel object set and ties feature-specific implementation units to Kconfig options.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
Kbuild includes common boot, process, trap, and setup objects unconditionally, then adds ISA-specific entry/interrupt files and optional subsystems such as SMP, MCIP, unwind, kprobes, kgdb, perf, and jump labels via `obj-$(CONFIG_...)`.

## Dependencies
- Depends on Kconfig-selected objects and the ARC arch Kbuild hierarchy.

## Integration Points
This file is the build-time integration map for the ARC kernel directory. It determines which implementation units can satisfy declarations in the ARC headers.

## Risks
Any object-selection mistake becomes a missing-symbol, duplicate-symbol, or dead-feature problem. ISA-specific entry files are especially sensitive because exactly one family must be linked.

## Test/Build Signals
Primary build signal for this subset. Successful ARC kernel linkage confirms that the selected object graph is internally consistent.
