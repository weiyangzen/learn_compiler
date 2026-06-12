# Research: sources/linux/arch/mips/alchemy/Makefile

## Purpose
This makefile maps Alchemy board Kconfig selections to the corresponding board support object files.

## Important APIs/Data Structures
It contains three `obj-$(CONFIG_...)` assignments:
`board-gpr.o` for `CONFIG_MIPS_GPR`
`board-mtx1.o` for `CONFIG_MIPS_MTX1`
`board-xxs1500.o` for `CONFIG_MIPS_XXS1500`

## Control Flow
There is no runtime logic. During build evaluation, the enabled board symbol contributes exactly one board object to the `arch/mips/alchemy` subtree.

## Dependencies
It depends on the board symbols defined in `arch/mips/alchemy/Kconfig`.

## Integration Points
This file is included when the `alchemy/` directory is selected from `arch/mips/Kbuild.platforms`. It is the direct link between Kconfig board choice and the board-specific C implementation files.

## Risks
The DB1XXX path is notable because it is not represented here; that board family is implemented elsewhere, so readers can incorrectly assume the choice is incomplete. Otherwise the main risk is simple symbol drift between Kconfig and Makefile.

## Test/Build Signals
The selected board object should appear in the MIPS link inputs. If no board symbol is enabled, this file contributes nothing by itself.
