# Research: sources/linux/drivers/vfio/fsl-mc/Makefile

## Purpose
This Makefile builds the VFIO fsl-mc bus driver.

## Important APIs and Data Structures
It composes `vfio-fsl-mc.o` from `vfio_fsl_mc.o` and `vfio_fsl_mc_intr.o`, enabled by `CONFIG_VFIO_FSL_MC`.

## Control Flow
Kbuild emits the aggregate object whenever `VFIO_FSL_MC` is selected as built-in or module. Both core device handling and interrupt handling are always linked together for this driver.

## Dependencies
The controlling symbol comes from the local Kconfig and depends on `FSL_MC_BUS`; interrupt support assumes eventfd selected by Kconfig.

## Integration Points
The Makefile joins the fsl-mc VFIO device implementation with its IRQ eventfd implementation and links the result through the top-level VFIO Makefile.

## Risks
Any future optionalization of IRQ support would require changes here. If one source file changes exported helper names, the aggregate object link will fail.

## Test and Build Signals
Expected signals are successful compile and link of `vfio-fsl-mc.o` with both source objects and omission when `CONFIG_VFIO_FSL_MC` is disabled.
