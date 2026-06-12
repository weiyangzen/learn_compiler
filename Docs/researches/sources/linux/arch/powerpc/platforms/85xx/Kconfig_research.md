# Research: sources/linux/arch/powerpc/platforms/85xx/Kconfig

## Purpose
This Kconfig file defines the broad Freescale Book-E/85xx platform menu and all board symbols under it, including the two BSC913x boards in this work item.

## Important APIs/Data Structures
Key symbols relevant to this subset are `FSL_SOC_BOOKE`, `BSC9131_RDB`, and `BSC9132_QDS`. The file also selects shared infrastructure such as `FSL_SOC`, `MPIC`, `HAVE_PCI`, `FSL_PCI`, `FSL_CORENET_RCPM`, and serial/debug support.

## Control Flow
There is no runtime flow. The file decides which 85xx board objects are compiled and which cross-cutting architecture facilities are selected for the entire Book-E platform family.

## Dependencies
Top-level dependency is `PPC_E500`, with many entries further scoped to `PPC32` for 32-bit boards like the BSC913x systems.

## Integration Points
Controls the sibling 85xx `Makefile` and the inclusion of `bsc913x_qds.c` and `bsc913x_rdb.c` in the kernel image.

## Risks
Because this menu covers many unrelated boards, subtle config interactions can alter shared infrastructure, especially SMP, PCI, and power-management support that some board files expect.

## Test/Build Signals
The visible signal is which 85xx board objects and common subsystems are built. There are no direct runtime behaviors in the Kconfig file.
