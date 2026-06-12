# Research: sources/linux/drivers/soc/samsung/exynos3250-pmu.c

## Purpose
Provides Exynos3250-specific PMU register tables and callbacks used by the Exynos PMU core for low-power modes and initialization.

## Important APIs/Data Structures
- `exynos3250_pmu_config[]` maps many Exynos3 PMU registers to AFTR, W-AFTR, and SLEEP values.
- `exynos3250_list_feed[]` lists option registers where SC feedback behavior is configured.
- `exynos3250_powerdown_conf_extra()` adjusts option registers and sleep-mode oscillator/regulator durations.
- `exynos3250_pmu_init()` programs L2/ACE behavior, standby-WFI, and PSHOLD output/enable bits.
- `exynos3250_pmu_data` exports the table and callbacks.

## Control Flow
The PMU core selects `exynos3250_pmu_data` from match data, calls `pmu_init()` during probe, and later calls `powerdown_conf_extra()` from `exynos_sys_powerdown_conf()`. The extra callback enables SC feedback for listed power domains and, for sleep mode, writes duration registers.

## Dependencies
Depends on public Exynos PMU register definitions, raw PMU access helpers from `exynos-pmu.c`, and the `struct exynos_pmu_data` contract.

## Integration Points
Referenced by the PMU core match table for `samsung,exynos3250-pmu` when ARM PMU data is enabled.

## Risks
The register table is hardware-specific and long; wrong values can break suspend/resume or power-domain retention. PSHOLD setup affects system power control and must match board wiring.

## Test/Build Signals
Build with `CONFIG_EXYNOS_PMU_ARM_DRIVERS`. Runtime validation is successful PMU probe and reliable AFTR/W-AFTR/SLEEP transitions on Exynos3250.
