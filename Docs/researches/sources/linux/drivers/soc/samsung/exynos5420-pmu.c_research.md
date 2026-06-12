# Research: sources/linux/drivers/soc/samsung/exynos5420-pmu.c

## Purpose
This file supplies Exynos5420 PMU policy data and initialization hooks for the shared Samsung Exynos PMU driver. It describes system power-down register values for AFTR, LPA, and SLEEP states, performs SoC-specific PMU setup, and records the current CPU cluster before power-down so resume firmware can return to the right cluster.

## Important APIs/data structures
The central data structure is `exynos5420_pmu_config`, an array of `struct exynos_pmu_conf` entries terminated by `PMU_TABLE_END`. `exynos5420_list_disable_pmu_reg` lists local block clock/reset PMU registers that are forced low during PMU init. `exynos5420_pmu_data` exposes `.pmu_config`, `.pmu_init`, and `.powerdown_conf` to the generic Exynos PMU infrastructure.

## Control flow
The platform PMU driver consumes `exynos5420_pmu_data`. During initialization, `exynos5420_pmu_init()` clears selected local power-block registers, enables standby-WFI behavior, disables L2 retention, masks LPI paths that can deadlock, sets ACE/ACP deactivate skip bits, programs reset timing and interrupt spread controls, then logs initialization. Before power-down, `exynos5420_powerdown_conf()` reads the MPIDR cluster affinity and writes it to `EXYNOS_IROM_DATA2`.

## Dependencies
The code depends on Samsung PMU register definitions from `exynos-regs-pmu.h`, common PMU helpers from `exynos-pmu.h`, raw PMU read/write helpers, and ARM MPIDR access.

## Integration points
Integration is through the `const struct exynos_pmu_data exynos5420_pmu_data` symbol, which board/SoC matching code can bind to Exynos5420-compatible PMU devices.

## Risks
Register tables are hardware-contract data; incorrect offsets or state values can break suspend/resume or power domains. The cluster handoff assumes `MPIDR_AFFINITY_LEVEL(..., 1)` matches firmware expectations. LPI and L2 changes are subtle low-power errata workarounds.

## Test/build signals
Build coverage requires Exynos PMU support and the Exynos5420 register definitions. Runtime signals are the `EXYNOS5420 PMU initialized` log, successful AFTR/LPA/SLEEP transitions, and resume on the expected CPU cluster without PMU timeout or bus deadlock symptoms.
