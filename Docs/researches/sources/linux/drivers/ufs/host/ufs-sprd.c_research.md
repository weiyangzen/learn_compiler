# Research: sources/linux/drivers/ufs/host/ufs-sprd.c

## Purpose
This file implements the UNISOC/SPRD UFS host variant driver for UMS9620/N6-style controllers. It supplies reset, syscon, regulator, crypto enable, PHY initialization, hibern8 notification, and PM behavior on top of generic UFSHCD platform glue.

## Important APIs and Data Structures
Runtime state uses `struct ufs_sprd_host` plus SoC data in `struct ufs_sprd_priv` from `ufs-sprd.h`. Key callbacks are `ufs_sprd_n6_init()`, `sprd_ufs_n6_hce_enable_notify()`, `sprd_ufs_pwr_change_notify()`, `sprd_ufs_n6_h8_notify()`, `ufs_sprd_n6_device_reset()`, and `ufs_sprd_suspend()`. Helper wrappers access syscon regmaps, reset controls, regulators, UniPro version, and UIC completion interrupt enable state.

## Control Flow
Probe matches `sprd,ums9620-ufs` and passes its embedded vops to `ufshcd_pltfrm_init()`. Common init allocates variant state, copies private data from match data, enables clock gating, crypto, and WriteBooster capabilities, sets a DME command delay quirk, and parses reset/syscon/regulator resources. N6 init enables the MPHY regulator and attempts secure monitor crypto-key access. HCE `PRE_CHANGE` sets SRAM-related syscon bits, resets the host, and re-enables crypto access; `POST_CHANGE` programs PHY DME attributes and reads the UniPro version.

## Dependencies
The driver depends on device tree, syscon/regmap phandles, reset controller, regulator framework, ARM SMCCC secure calls, UFSHCD platform glue, and constants from `ufs-sprd.h`.

## Integration Points
It registers platform driver `ufshcd-sprd`, shares common UFS resources via `ufshcd-pltfrm.c`, uses secure firmware through `arm_smccc_smc()` for UFS crypto access, and coordinates hibern8 entry/exit with AON/APB syscon clock bits and UIC completion interrupt masking.

## Risks
Crypto support is disabled dynamically if secure key access fails, so boot logs and capability state matter. HCE and hibern8 flows depend on syscon bit ordering and interrupt masking; mistakes can race UFSHCI access during hibern8. Resource lookup is mandatory for named reset/syscon/regulator entries in the SoC data. The probe assumes a valid OF match before dereferencing match data.

## Test and Build Signals
Build requires UNISOC UFS host support plus SMCCC, syscon, reset, regulator, and UFS platform APIs. Runtime signals include successful regulator enable, host/device reset pulses, HCE post-change PHY setup without timeout, UniPro version read, working hibern8 entry/exit, and expected crypto capability retention or logged disablement.
