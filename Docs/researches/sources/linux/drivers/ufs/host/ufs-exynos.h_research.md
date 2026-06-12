# Research: sources/linux/drivers/ufs/host/ufs-exynos.h

## Purpose
This header defines the Exynos UFS private register offsets, UniPro/MPHY MIBs, timing constants, private state structures, per-SoC driver-data contracts, MMIO helpers, and small debug-mode helpers used by `ufs-exynos.c`.

## Important APIs/Data Structures
Important structures are `struct exynos_ufs_uic_attr`, `struct exynos_ufs_drv_data`, `struct ufs_phy_time_cfg`, and `struct exynos_ufs`. The `EXYNOS_UFS_OPT_*` flags encode per-SoC behavioral switches. `EXYNOS_UFS_MMIO_FUNC()` generates `hci_*`, `unipro_*`, and `ufsp_*` read/write wrappers. `exynos_ufs_calc_time_cntr()` is declared for timing conversion.

## Control Flow
The header has no standalone runtime flow, but it shapes the flow in the C file: SoC match data uses function pointers in `exynos_ufs_drv_data`; lane iteration macros walk RX/TX lanes according to `avail_ln_*` and `rx_sel_idx`; inline helpers toggle debug mode and override timing mode through DME writes.

## Dependencies
It assumes UFSHCD/UniPro definitions, Linux bit macros, PHY/regmap/clock objects used through pointers, and Exynos-specific named MMIO regions. The generated MMIO helpers depend on `reg_hci`, `reg_unipro`, and `reg_ufsp` members being mapped before use.

## Integration Points
The C driver includes this header for all SoC-specific configuration. The structures are also the integration contract between OF match data, generic UFSHCD variant ops, and SoC hook functions.

## Risks
Many constants are hardware register offsets and vendor MIBs; mistakes are hard to detect at compile time and usually appear as link-startup or PM failures. The GS101 comments note offsets that intentionally differ from the TRM, so “cleanup” based on documentation alone is risky. The lane macros depend on correct `rx_sel_idx` quirk handling.

## Test/Build Signals
Compile errors in `ufs-exynos.c` catch structural drift. Runtime validation comes indirectly from successful Exynos link startup, PHY calibration, hibern8 entry/exit, and per-SoC match data using the intended option flags and hooks.
