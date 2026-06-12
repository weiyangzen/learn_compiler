# Research: sources/linux/drivers/mmc/host/dw_mmc-exynos.h

## Purpose

Defines Exynos/ARTPEC-specific DW MMC register offsets and bitfield helpers used by `dw_mmc-exynos.c` for clock selection, HS400 data strobe control, SMU/protector registers, fixed clock dividers, and minimum input clock constraints.

## Important APIs and Data Structures

- Register offsets include `SDMMC_CLKSEL`, `SDMMC_CLKSEL64`, HS400 DQS/async FIFO/delay-line registers, and SMU protector registers.
- `SDMMC_CLKSEL_*` macros encode and extract sample phase, drive phase, and CIU divider fields.
- `DATA_STROBE_EN`, `AXI_NON_BLOCKING_WR`, and DQS delay macros control HS400 data strobe behavior.
- `SDMMC_MPSCTRL_*` macros define security/protector access bits.
- Fixed divider constants cover Exynos4210, Exynos4412, and HS400, plus `EXYNOS_CCLKIN_MIN`.

## Control Flow

The header has no runtime flow. It supplies constants and macros used when Exynos code parses timing properties, programs `CLKSEL`/`CLKSEL64`, saves/restores HS400 state, and initializes SMU access windows.

## Dependencies

It depends on generic bit macros such as `BIT()` being available through including C files. It is tightly coupled to `dw_mmc-exynos.c` and the DesignWare MMC register access helpers from `dw_mmc.h`.

## Integration Points

`dw_mmc-exynos.c` includes this header directly. The macros integrate Exynos-specific hardware fields into the generic DW MMC callback model without exposing them to other platform drivers.

## Risks

The bitfield macros encode SoC-specific hardware ABI and are reused across multiple controller generations. Incorrect register choice (`CLKSEL` vs `CLKSEL64`) or divider constants would distort bus clocks and tuning windows.

## Test and Build Signals

Compile coverage comes through the Exynos DW MMC driver. Runtime validation is indirect: correct clock dividers, stable tuning, working HS400 strobe behavior, and SMU register setup without access faults.
