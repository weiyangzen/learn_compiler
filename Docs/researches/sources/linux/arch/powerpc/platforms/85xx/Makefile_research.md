# Research: sources/linux/arch/powerpc/platforms/85xx/Makefile

## Purpose
This Makefile maps 85xx Kconfig selections to concrete platform object files, including the BSC913x board files in this work item.

## Important APIs/Data Structures
The relevant object mappings are `bsc913x_rdb.o` for `CONFIG_BSC9131_RDB` and `bsc913x_qds.o` for `CONFIG_BSC9132_QDS`, alongside common support like `common.o`, optional SMP objects, and many other board files.

## Control Flow
There is no runtime flow. The file conditionally adds common, power-management, and board-specific objects based on configuration.

## Dependencies
Depends on the 85xx Kconfig symbols, plus `CONFIG_SMP` and `CONFIG_FSL_CORENET_RCPM` for common infrastructure choices.

## Integration Points
Links the BSC913x board files against the larger 85xx platform support stack, including shared `common.o` and optional SMP support.

## Risks
The shared 85xx infrastructure changes with config, especially SMP and power-management support, so board behavior depends on more than the board symbol alone.

## Test/Build Signals
The build artifact composition is the direct signal. There are no standalone runtime effects from this Makefile.
