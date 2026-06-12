# Research: sources/linux/drivers/soc/fsl/dpio/Makefile

## Purpose
Builds the DPAA2 DPIO driver module/object from its component source files.

## Important APIs/Data Structures
`fsl-mc-dpio-objs` combines `dpio.o`, `qbman-portal.o`, `dpio-service.o`, and `dpio-driver.o`. The aggregate target is controlled by `CONFIG_FSL_MC_DPIO`.

## Control Flow
Kbuild links the command API, low-level QBMan portal implementation, service API, and MC bus driver into one DPIO driver.

## Dependencies
Depends on the top-level FSL Kconfig enabling `FSL_MC_DPIO`.

## Integration Points
This file is the build point where the MC object driver and exported DPAA2 IO service APIs become one module.

## Risks
Omitting any component would leave unresolved internal references or an incomplete runtime stack. The object list order should keep no hidden init ordering assumptions beyond normal linking.

## Test/Build Signals
With `CONFIG_FSL_MC_DPIO=m/y`, build output should produce `fsl-mc-dpio` from all four listed objects.
