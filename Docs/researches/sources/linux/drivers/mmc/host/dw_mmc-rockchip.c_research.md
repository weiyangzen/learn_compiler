# Research: sources/linux/drivers/mmc/host/dw_mmc-rockchip.c

## Purpose

Adds Rockchip-specific timing, phase control, tuning, card-detect IRQ index, runtime PM, and minimum-clock handling to the common DW MMC platform driver.

## Important APIs and Data Structures

- `struct dw_mci_rockchip_priv_data` stores drive/sample clocks, default sample phase, number of tuning phases, internal-phase mode, and saved phases.
- `rockchip_mmc_get_phase()` / `rockchip_mmc_set_phase()` abstract external clock phase APIs versus RK3576-style internal phase registers.
- `dw_mci_rk3288_set_ios()` updates CIU clock rate, bus frequency, sample phase, and drive phase by timing mode.
- `dw_mci_rk3288_execute_tuning()` scans sample phases, extracts valid ranges, and chooses the midpoint of the longest range.
- `dw_mci_rk3288_parse_dt()` and `dw_mci_rk3576_parse_dt()` parse tuning phase properties and select external or internal phase control.
- `rk2928_drv_data`, `rk3288_drv_data`, and `rk3576_drv_data` provide SoC-specific callback sets.

## Control Flow

Probe enables runtime PM/autosuspend, matches driver data, and calls `dw_mci_pltfm_register()`. Parse callbacks allocate private data, read desired phase counts and defaults, and get phase clocks or enable internal phase mode. Init sets SDIO IRQ slot 8, adjusts RK3288 bus clock/minimum frequency, and enables memory clock autogating for internal phase controllers.

On `set_ios`, RK3288-compatible code sets `ciu_clk` to the required source rate, updates `host->bus_hz`, applies sample phase from device tree/defaults, and computes drive phase defaults by timing mode unless overridden by phase map. Tuning scans the configured phase count, skips near known-bad regions to reduce slow tests, merges wraparound ranges, and programs the selected phase.

## Dependencies

The file depends on clk phase/rate APIs, OF properties, runtime PM, MMC slot GPIO helpers, HW bitfield helpers, and the DW MMC platform/common headers.

## Integration Points

It binds `"rockchip,rk2928-dw-mshc"`, `"rockchip,rk3288-dw-mshc"`, and `"rockchip,rk3576-dw-mshc"`. The common DW MMC core invokes its `parse_dt`, `init`, `set_ios`, and `execute_tuning` callbacks. Runtime PM wrappers save and restore internal phase registers around common DW suspend/resume.

## Risks

Tuning requires a sample clock unless using internal phase support; missing external clocks make tuning fail. Internal phase math depends on estimated fine-delay size and active CIU clock rate, and returns `-EINVAL` if the clock rate is zero. `desired-num-phases` affects allocation and tuning scan behavior. Runtime suspend/resume must restore internal phase settings before enabling memory clock autogating.

## Test and Build Signals

Runtime signals include RK3288 minimum-frequency discovery, successful tuning logs with selected phase, runtime PM autosuspend/resume without phase loss, and SDIO IRQ behavior on interrupt 8. Build coverage should include clk phase support and runtime PM.
