# Research: sources/linux/drivers/mmc/host/dw_mmc-pltfm.h

## Purpose

Declares the platform glue interface shared by generic and vendor-specific DW MMC platform drivers.

## Important APIs and Data Structures

- `dw_mci_pltfm_register(struct platform_device *pdev, const struct dw_mci_drv_data *drv_data)` registers a platform-backed DW MMC host with optional vendor driver data.
- `dw_mci_pltfm_remove(struct platform_device *pdev)` removes a platform-backed host.
- `dw_mci_pmops` exposes common DW MMC power-management operations for platform drivers.

## Control Flow

The header has no runtime flow. Platform drivers include it, pass their matched `struct dw_mci_drv_data` into `dw_mci_pltfm_register()` from probe, call `dw_mci_pltfm_remove()` from remove, and reference `dw_mci_pmops` in their `struct platform_driver`.

## Dependencies

The declarations depend on `struct platform_device`, `struct dw_mci_drv_data`, and `struct dev_pm_ops` being visible through including C files and `dw_mmc.h`.

## Integration Points

It is used by `dw_mmc-pltfm.c` and vendor glue files such as BlueField, Exynos, HiSilicon, K3, Rockchip, and StarFive drivers.

## Risks

Because this header only declares common glue, the main risk is ABI drift: vendor drivers and the implementation in `dw_mmc-pltfm.c` must agree on probe/remove semantics and PM ops availability.

## Test and Build Signals

Compile all DW MMC platform variants to ensure declarations match exported symbols. Runtime coverage is indirect through successful vendor platform probe and remove paths.
