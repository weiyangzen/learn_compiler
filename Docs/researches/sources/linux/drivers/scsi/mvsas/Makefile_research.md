# Research: sources/linux/drivers/scsi/mvsas/Makefile

## Purpose
Builds the Marvell mvsas driver object and applies optional debug compiler flags.

## Important APIs/Data Structures
Defines `ccflags-$(CONFIG_SCSI_MVSAS_DEBUG) := -DMV_DEBUG`, adds `mvsas.o` under `CONFIG_SCSI_MVSAS`, and composes it from `mv_init.o`, `mv_sas.o`, `mv_64xx.o`, and `mv_94xx.o`.

## Control Flow
There is no runtime flow. During kernel build, enabling `SCSI_MVSAS` links the common core, PCI/init logic, and both chip-family implementations into one driver object.

## Dependencies
Depends on Kbuild variables from the local Kconfig and on the presence of the listed object sources in the mvsas directory.

## Integration Points
Connects the Kconfig symbols to actual compilation. `mv_64xx.o` and `mv_94xx.o` supply dispatch tables selected by PCI IDs in `mv_init.c`; `mv_sas.o` supplies common libsas command and event logic.

## Risks
Because both chip-family implementations are always linked when the driver is enabled, build failures in either family break the whole module. Debug builds alter compiled logging behavior through `MV_DEBUG`.

## Test/Build Signals
Build with `CONFIG_SCSI_MVSAS` as module and built-in. Also compile with debug on/off to verify `MV_DEBUG` conditionals, and with tasklet mode enabled because that path is selected in C code by Kconfig rather than this Makefile.
