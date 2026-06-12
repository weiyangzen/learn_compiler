# Research: sources/linux/drivers/ufs/host/ufs-rockchip.c

## Purpose
This file implements the Rockchip RK3576 UFS host variant driver. It wires Rockchip-specific reset, clocks, GPIO device reset, MPHY register programming, power-management levels, and platform probe/remove into the generic UFSHCD platform driver.

## Important APIs and Data Structures
The private state is `struct ufs_rockchip_host` from `ufs-rockchip.h`. Key callbacks are `ufs_rockchip_rk3576_init()`, `ufs_rockchip_hce_enable_notify()`, `ufs_rockchip_rk3576_phy_init()`, and `ufs_rockchip_device_reset()`, grouped in `ufs_hba_rk3576_vops`. PM callbacks wrap generic `ufshcd_*` suspend/resume routines while managing the `ref_out` clock and generic power-domain hints.

## Control Flow
Probe obtains match data for RK3576 and calls `ufshcd_pltfrm_init()`. Variant init sets UFSHCD quirks and capabilities, sets default runtime/system PM levels to level 5, then maps named MMIO resources `hci_grf`, `mphy_grf`, and `mphy`, gets resets, enables clocks, obtains the reset GPIO, and stores variant state. HCE `PRE_CHANGE` resets the controller; `POST_CHANGE` resets and enables DME before PHY initialization. PHY init writes DME and MPHY registers for two lanes, then configures link connection attributes.

## Dependencies
The driver depends on device tree match `rockchip,rk3576-ufshc`, named platform resources, reset controls, GPIO descriptors, clocks, generic power domains, wakeup/PM helpers, UFSHCD core APIs, and Rockchip register definitions in `ufs-rockchip.h`.

## Integration Points
It registers platform driver `ufshcd-rockchip`, delegates common setup to `ufshcd-pltfrm.c`, and supplies RK3576-specific callbacks through `struct ufs_hba_variant_ops`. PM integration is split between Rockchip clock/genpd handling and generic UFSHCD runtime/system suspend flows.

## Risks
The PHY sequence uses fixed two-lane programming and hard-coded MPHY values; board or SoC variants with different lane topology need new data. Missing named resources, reset lines, reset GPIO, or `ref_out` clock fails probe. Runtime and system suspend turn off `ref_out`; resume depends on re-enabling it and, for runtime resume, re-resetting the controller before generic UFS resume.

## Test and Build Signals
Build requires Rockchip UFS host support plus clock/reset/GPIO/PM-domain APIs. Runtime signals include successful mapping of all named resources, DME reset/enable success after HCE, link startup after PHY programming, GPIO device reset pulse behavior, and suspend/resume logs free of `ref_out` enable failures.
