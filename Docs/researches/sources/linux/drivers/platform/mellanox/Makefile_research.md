# Research: sources/linux/drivers/platform/mellanox/Makefile

## Purpose
This Makefile maps Mellanox/Nvidia platform Kconfig symbols to their driver objects.

## Important APIs/Data Structures
Object mappings include `mlx-platform.o`, `mlxbf-bootctl.o`, `mlxbf-pmc.o`, `mlxbf-tmfifo.o`, `mlxreg-dpu.o`, `mlxreg-hotplug.o`, `mlxreg-io.o`, `mlxreg-lc.o`, and `nvsw-sn2201.o`.

## Control Flow
Kbuild includes each object when the corresponding `CONFIG_*` symbol is enabled. There are no composite object lists in this file.

## Dependencies
Dependencies are declared in `Kconfig`; this Makefile assumes selected symbols have already satisfied subsystem requirements.

## Integration Points
It connects the Mellanox platform Kconfig menu to individual platform driver source files in the same directory.

## Risks
The mapping is simple, so risks are mostly naming consistency with Kconfig symbols and source files. Whitespace inconsistency around two assignments has no build impact.

## Test/Build Signals
Expected module artifacts correspond one-to-one with enabled symbols, such as `mlx-platform.ko`, `mlxbf-bootctl.ko`, `mlxreg-hotplug.ko`, and `nvsw-sn2201.ko`.
