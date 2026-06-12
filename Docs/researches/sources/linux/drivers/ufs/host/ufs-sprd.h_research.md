# Research: sources/linux/drivers/ufs/host/ufs-sprd.h

## Purpose
This header defines UNISOC/SPRD UFS host constants and private data layouts used by `ufs-sprd.c`.

## Important APIs and Data Structures
The header defines vendor DME attributes such as `RXSQCONTROL`, `CBRATESEL`, `CBCREG*`, and `VS_MPHYDISABLE`; APB syscon offsets and masks for UFS device reference clock and USB31 PLL routing; and the SMCCC call value `SPRD_SIP_SVC_STORAGE_UFS_CRYPTO_ENABLE`. Data structures include `struct ufs_sprd_rst`, `struct ufs_sprd_syscon`, `struct ufs_sprd_vreg`, `struct ufs_sprd_priv`, and `struct ufs_sprd_host`.

## Control Flow
The header itself is declarative. The C file fills arrays in `struct ufs_sprd_priv` with resource names and a `struct ufs_hba_variant_ops`, then common init walks those arrays to acquire reset controls, regmaps, and regulators. HCE, crypto, PHY, and hibern8 callbacks consume the constants to program DME attributes and syscon bits.

## Dependencies
It relies on ARM SMCCC macro definitions, regulator/reset/regmap types from including contexts, and UFSHCD variant ops definitions. It is private to the SPRD driver and not a public kernel interface.

## Integration Points
`struct ufs_sprd_priv` is the match-data object connected to OF compatibles, while `struct ufs_sprd_host` is attached to the `ufs_hba` through `ufshcd_set_variant()`. The constants are the glue between UFSHCD callbacks and UNISOC PHY, syscon, reset, and secure monitor controls.

## Risks
The named-resource arrays depend on index enums remaining aligned with callback expectations. The secure call ID is a firmware ABI and must match platform firmware. Incorrect APB masks can break hibern8 clock handling or PHY reference routing.

## Test and Build Signals
Build signals include successful compilation of `ufs-sprd.c` with SMCCC and UFS definitions. Runtime confirmation is indirect through successful resource parsing, secure crypto enable behavior, PHY SRAM readiness polling, and hibern8 clock toggling on supported UMS9620 devices.
