# Research: sources/linux/drivers/soc/fsl/Makefile

## Purpose
Maps FSL SoC Kconfig options to built objects and subdirectories.

## Important APIs/Data Structures
Rules include `qbman/` for `CONFIG_FSL_DPAA`, `qe/` for QUICC/CPM, `rcpm.o`, `guts.o`, `dpio/`, and `dpaa2-console.o`.

## Control Flow
Kbuild traverses subdirectories or links objects according to the selected config symbols.

## Dependencies
Relies on `drivers/soc/fsl/Kconfig` and subordinate Kconfig files to enforce dependency correctness.

## Integration Points
This file ties DPAA1, DPAA2, GUTS, RCPM, and QE support into the kernel build.

## Risks
Whitespace or object-list errors can omit complete subsystems. The DPIO and DPAA1 subdirectories contain multi-object modules with internal dependencies.

## Test/Build Signals
Build logs should enter `qbman/` for `FSL_DPAA=y`, `dpio/` for `FSL_MC_DPIO`, and compile `guts.o` when selected or selected by DPIO.
