# Research: sources/linux/arch/arm/mach-omap2/clkt2xxx_virt_prcm_set.c

## Purpose
Implements the virtual `virt_prcm_set` DVFS clock for OMAP2xxx, mapping requested MPU rates onto precomputed PRCM configuration tables and applying the selected rate set.

## Important APIs/data structures
- Globals `cpu_mask`, `curr_prcm_set`, `rate_table`, and `sys_ck_rate`.
- `omap2_table_mpu_recalc()`: reports current MPU speed from `curr_prcm_set`.
- `omap2_determine_rate_to_table()`: chooses the highest valid rate not exceeding the request.
- `omap2_select_table_rate()`: applies a selected PRCM rate set.
- `omap2xxx_clkt_vps_check_bootloader_rates()` and `omap2xxx_clkt_vps_late_init()`.
- `omap2xxx_clkt_vps_init()`: registers the virtual clock when OF is enabled.

## Control flow
Initialization captures `sys_ck` rate, infers the bootloader-selected PRCM set, allocates a synthetic `clk_hw_omap`, and registers it as `virt_prcm_set` with `cpufreq_ck` aliasing. When a new rate is selected, the code scans `rate_table` for a compatible entry matching `cpu_mask` and oscillator rate, updates `curr_prcm_set`, and either performs simple SDRC source switching or a full PRCM reprogramming sequence under IRQ disable using divider updates, SDRC bypass setup, `omap2_set_prcm()`, and SDRC parameter reinitialization.

## Dependencies
Depends on OMAP2xxx rate-table definitions and PRCM structures from `opp2xxx.h`, clock core support, cpufreq-facing clock registration, SDRC helpers, and PRCM low-level accessors.

## Integration points
Bridges old OMAP2 DVFS/rate-table logic into the generic clock framework by presenting a synthetic clock that cpufreq can target. `clkt2xxx_dpllcore.c` also consumes `curr_prcm_set`.

## Risks
The file assumes a static, correct rate table and oscillator frequency. It uses legacy global state rather than per-device objects, so concurrency and composability are limited. Full rate-set transitions modify many interdependent registers and disable IRQs, so failures are high impact.

## Test/build signals
Build signals include OF-gated registration support and successful linkage against cpufreq/clock/SDRC code. Runtime indicators are correct bootloader-rate detection, valid rounded rates, and stable DVFS transitions. Unsupported rates log an informational message and return `-EINVAL`.
