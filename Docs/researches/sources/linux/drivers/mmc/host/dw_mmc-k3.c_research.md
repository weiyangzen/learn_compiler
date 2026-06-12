# Research: sources/linux/drivers/mmc/host/dw_mmc-k3.c

## Purpose

Provides HiSilicon K3-family DW MMC extensions for Hi4511, Hi6220, and Hi3660 controllers. It handles clock rates, voltage switching through syscon/regulator state, SoC-specific timing registers, SD/SDIO timing tables, and tuning phase selection.

## Important APIs and Data Structures

- `struct k3_priv` stores current bus speed and an optional peripheral syscon regmap.
- `dw_mci_hi6220_caps[]` provides per-controller capabilities.
- `struct hs_timing` and `hs_timing_cfg` encode drive phase, sample delay, and sample phase limits by timing mode and controller index.
- `dw_mci_hi6220_parse_dt()` allocates private state and looks up `"hisilicon,peripheral-syscon"`.
- `dw_mci_hi6220_switch_voltage()` and `dw_mci_hi3660_switch_voltage()` update syscon bits and regulators for 1.8V/3.0V transitions.
- `dw_mci_hs_set_timing()` programs GPIO, `UHS_REG_EXT`, and `ENABLE_SHIFT` timing controls.
- `dw_mci_hi3660_execute_tuning()` scans phases and chooses the middle of the longest valid bit range.

## Control Flow

Probe matches the compatible and registers the selected `dw_mci_drv_data`. Generic K3 and Hi6220 `set_ios` callbacks update clock sources and `host->bus_hz`. Hi3660 init enables card-read threshold and applies legacy timing, then `set_ios` scales requested card clock by `GENCLK_DIV + 1`, programs high-speed timing, and resets `current_speed` to force bus setup.

Voltage switching updates syscon selection bits and then regulators where present. Hi3660 tuning cycles through 40 attempts over 32 phases, builds a bitmask of passing sample phases, selects the best midpoint with `dw_mci_get_best_clksmpl()`, and reprograms that phase.

## Dependencies

The file depends on clk APIs, syscon/regmap, regulators, MMC host/timing definitions, platform OF matching, and DW MMC platform/common headers.

## Integration Points

It binds `"hisilicon,hi3660-dw-mshc"`, `"hisilicon,hi4511-dw-mshc"`, and `"hisilicon,hi6220-dw-mshc"`. The common DW MMC core calls its callbacks for parse/init/set_ios/tuning/voltage switching.

## Risks

Timing table indexing uses `host->mmc->index`, so unexpected controller indexes return `-EINVAL`. Voltage switching is skipped for SDIO ID 2 on Hi3660 and silently becomes a no-op if syscon is absent. Hi6220 tuning is stubbed as success, which means upper layers will not get real tuning validation. Clock dividers and sample delay enable rules are tightly coupled to SoC register semantics.

## Test and Build Signals

Build with regulator and syscon support. Runtime signals include successful syscon lookup where expected, correct voltage switching at 1.8V/3.3V, Hi3660 tuning logs with `best_clksmpl`, and stable operation across SD and SDIO controller indexes.
