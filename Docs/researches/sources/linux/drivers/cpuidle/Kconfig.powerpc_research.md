# Research: sources/linux/drivers/cpuidle/Kconfig.powerpc

## Purpose
This file defines the PowerPC cpuidle configuration entries for pSeries and PowerNV platforms.

## Important APIs/Data Structures
- `config PSERIES_CPUIDLE` enables the pSeries cpuidle driver.
- `config POWERNV_CPUIDLE` enables the bare-metal PowerNV cpuidle driver.

## Control Flow
- Selecting either symbol causes the corresponding PowerPC driver object to be compiled and linked by `drivers/cpuidle/Makefile`.
- Both default to `y` on their supported platform families, so cpuidle is expected to be present in standard pSeries and PowerNV builds.

## Dependencies
- `PSERIES_CPUIDLE` depends on `PPC_PSERIES`.
- `POWERNV_CPUIDLE` depends on `PPC_POWERNV`.

## Integration Points
- The symbols feed directly into `cpuidle-pseries.c` and `cpuidle-powernv.c`.
- They expose platform-specific cpuidle support on top of the generic CPU idle framework selected in the parent Kconfig.

## Risks
- Because these default to `y`, regressions in their implementation have broad impact on the default platform experience.
- The symbols are simple and rely on the implementation files to do all runtime capability probing.

## Test/Build Signals
- Build signal is the presence of `cpuidle-pseries.o` and/or `cpuidle-powernv.o`.
- Runtime signals depend on firmware feature detection inside those drivers rather than extra Kconfig gating.
