# Research: sources/linux/drivers/ufs/host/cdns-pltfrm.c

## Purpose
This file is the Cadence UFS platform variant driver. It supplies Cadence-specific UFSHCD callbacks for HCLK divider programming, link-startup behavior, hibern8 L4 attribute preservation, and an optional M31 16 nm PHY tweak.

## Important APIs/Data Structures
`struct cdns_ufs_host` stores twelve L4 DME attributes across hibern8 transitions. Important callbacks are `cdns_ufs_init()`, `cdns_ufs_hce_enable_notify()`, `cdns_ufs_link_startup_notify()`, `cdns_ufs_hibern8_notify()`, and `cdns_ufs_m31_16nm_phy_initialization()`. Two `ufs_hba_variant_ops` instances represent generic Cadence and `cdns,ufshc-m31-16nm` variants.

## Control Flow
Probe matches the OF compatible, selects the matching `ufs_hba_variant_ops`, and calls `ufshcd_pltfrm_init()`. During host-controller enable PRE_CHANGE, the driver finds `core_clk` in `hba->clk_list_head`, writes `CDNS_UFS_REG_HCLKDIV`, and reads it back to flush the write. Before link startup it disables host TX LCC and disables auto-hibern8 by clearing `hba->ahit`. On hibern8 enter it snapshots transport-layer attributes; on hibern8 exit it restores them.

## Dependencies
The driver depends on platform devices, OF matching, the generic UFS platform layer, UFSHCD DME accessors, and clocks named `core_clk`. The M31 variant writes `CDNS_UFS_REG_PHY_XCFGD1` directly through `ufshcd_readl()`/`ufshcd_writel()`.

## Integration Points
It integrates with Kconfig symbol `SCSI_UFS_CDNS_PLATFORM`, the Makefile object `cdns-pltfrm.o`, device-tree compatibles `cdns,ufshc` and `cdns,ufshc-m31-16nm`, and the generic UFS PM callbacks in `dev_pm_ops`.

## Risks
If `core_clk` is missing or named differently, host-controller enable fails with `-EINVAL`. The L4 restore path assumes the snapshot was taken before hibern8 entry and that the twelve fixed indices remain aligned with the DME attributes. Disabling auto-hibern8 is a broad policy choice that can affect power behavior.

## Test/Build Signals
Compile coverage comes from `CONFIG_SCSI_UFS_CDNS_PLATFORM`. Runtime signals include successful `ufshcd_pltfrm_init()`, no HCLKDIV error, stable link startup, and hibern8 enter/exit without lost transport connection state.
