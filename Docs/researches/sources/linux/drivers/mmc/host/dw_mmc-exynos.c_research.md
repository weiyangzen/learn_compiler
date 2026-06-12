# Research: sources/linux/drivers/mmc/host/dw_mmc-exynos.c

## Purpose

Implements Samsung Exynos and Axis ARTPEC-8 specific extensions for the DW MMC core. It parses SoC-specific timing properties, configures clock sample/drive/divider fields, handles SMU/protector setup, HS400 strobe controls, tuning, extended timeouts, and runtime/system PM quirks.

## Important APIs and Data Structures

- `enum dw_mci_exynos_type` distinguishes Exynos4210/4412/5250/5420, SMU variants, Exynos7, Exynos7870, and ARTPEC-8.
- `struct dw_mci_exynos_priv_data` stores controller type, clock divider, SDR/DDR/HS400 timing words, tuned sample, current speed, DQS delay, and saved HS400 registers.
- `dw_mci_exynos_parse_dt()` reads compatible type plus `samsung,dw-mshc-*-timing` and optional `samsung,read-strobe-delay`.
- `dw_mci_exynos_set_ios()` selects timing fields, HS400 DQS settings, and clock rate for the requested MMC timing mode.
- `dw_mci_exynos_execute_tuning()` rotates through sample phases, records passing candidates, and selects a preferred phase.
- `exynos_drv_data` and `artpec_drv_data` install callbacks into the common DW MMC core.

## Control Flow

Probe enables runtime PM, obtains driver data from the OF match, and registers the device with `dw_mci_pltfm_register()`. The common DW probe then calls Exynos parse/init callbacks. Init configures SMU non-encryption access windows, saves and adjusts HS400 strobe registers on newer controllers, applies FIFO/timeout quirks, and scales `host->bus_hz` by the CIU divider.

During `set_ios`, the driver chooses SDR/DDR/HS400 timing values, writes `CLKSEL` or `CLKSEL64`, configures HS400 strobe/DQS bits, doubles requested clocks where required, and adjusts `ciu_clk`. Tuning cycles through sample values until it returns to the starting phase, then chooses the best candidate. PM paths force runtime suspend/resume and clear the wakeup interrupt bit after resume.

## Dependencies

The file depends on the DW MMC core/platform layer, Exynos register definitions from `dw_mmc-exynos.h`, Linux OF parsing, clocks, runtime PM, MMC timing constants, and platform driver infrastructure.

## Integration Points

It binds several Samsung and Axis compatibles and passes either `exynos_drv_data` or `artpec_drv_data` to the common platform registration path. Its callbacks are invoked by `dw_mmc.c` for `parse_dt`, `init`, `set_ios`, tuning, HS400 preparation, and ARTPEC-specific timeout operations.

## Risks

Timing register selection differs between older `CLKSEL` and newer `CLKSEL64` controllers, so type detection must match the compatible. Missing timing properties abort parse. SMU setup intentionally configures non-encryption mode; secure storage policies must be reviewed outside this file. HS400 setup is unsupported on older and ARTPEC-8 controllers, and wrong DQS delay can destabilize high-speed eMMC. PM resume must reapply SMU state after clocks/reset.

## Test and Build Signals

Build with `CONFIG_MMC_DW_EXYNOS` and runtime PM. Device tree tests should cover required timing arrays and optional HS400 delay. Runtime signals include correct bus rate logs, successful tuning without candidate warnings, HS400 transitions, ARTPEC extended timeout behavior, and resume without repeated wakeup interrupts.
