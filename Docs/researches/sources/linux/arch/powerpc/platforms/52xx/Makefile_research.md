# Research: sources/linux/arch/powerpc/platforms/52xx/Makefile

## Purpose
This Makefile selects which MPC52xx platform objects are built based on kernel configuration.

## Important APIs/Data Structures
The significant interface is the object list: always-built common PIC/common/GPT support, optional PCI support, board-specific objects, and PM assembly/C support under `CONFIG_PM`.

## Control Flow
There is no runtime flow. The file composes the platform archive by always including `mpc52xx_pic.o`, `mpc52xx_common.o`, and `mpc52xx_gpt.o`, adding board files by config, and conditionally adding `mpc52xx_sleep.o`, `mpc52xx_pm.o`, and Lite5200 suspend helpers.

## Dependencies
Depends on Kconfig symbols such as `CONFIG_PCI`, `CONFIG_PM`, and each board symbol.

## Integration Points
Connects Kconfig choices to the concrete platform implementation files in this directory.

## Risks
Because PM code is split across generic and Lite5200-specific objects, mismatched config expectations can change available suspend states substantially.

## Test/Build Signals
The main build signal is which objects are linked into the final platform image. There are no direct runtime signals from the Makefile itself.
