# Research: sources/linux/arch/mips/alchemy/Kconfig

## Purpose
This file defines the board-selection menu for the Alchemy MIPS family. It narrows a generic `MIPS_ALCHEMY` build down to one concrete board family or board-specific support package.

## Important APIs/Data Structures
The central structure is a `choice` named `Machine type` that depends on `MIPS_ALCHEMY`.
The selectable symbols are `MIPS_MTX1`, `MIPS_DB1XXX`, `MIPS_XXS1500`, and `MIPS_GPR`.
Each board symbol selects small capability sets such as `HAVE_PCI`, `GPIOLIB`, `SYS_SUPPORTS_LITTLE_ENDIAN`, and `SYS_HAS_EARLY_PRINTK`.

## Control Flow
Once `MIPS_ALCHEMY` is enabled in the top-level MIPS Kconfig, this file becomes visible. The user picks exactly one board option, with `MIPS_DB1XXX` as the default. The selected symbol then controls which board object is built by `arch/mips/alchemy/Makefile` and which additional capabilities become visible elsewhere in the kernel.

## Dependencies
The entire menu depends on `CONFIG_MIPS_ALCHEMY`. Some board options also pull in generic subsystems such as PCI or PATA support through `select`.

## Integration Points
This file is sourced from `arch/mips/Kconfig`. Its output symbols are consumed directly by `arch/mips/alchemy/Makefile` and by board C files that are compiled conditionally.

## Risks
The `choice` means only one board can be built into a single non-DT Alchemy kernel image through this menu. Capability selection is also board-specific, so misplacing a `select` can cause later probe or link failures that look like generic subsystem issues.

## Test/Build Signals
Choosing a board here should cause exactly one board object in `arch/mips/alchemy/` to build. `MIPS_DB1XXX` is the default, so unexpected DB1XXX code in a build often indicates the choice was never overridden.
