# Research: sources/linux/drivers/ufs/host/tc-dwc-g210-pltfrm.c

## Purpose
This file provides platform-bus glue for Synopsys DesignWare G210 UFS test chips. Unlike the PCI variant, it selects the 20-bit or 40-bit PHY configuration from the device-tree compatible string.

## Important APIs/Data Structures
Two `ufs_hba_variant_ops` structures are defined: `tc_dwc_g210_20bit_pltfm_hba_vops` and `tc_dwc_g210_40bit_pltfm_hba_vops`. Both use `ufshcd_dwc_link_startup_notify`; their `.phy_initialization` callbacks point to `tc_dwc_g210_config_20_bit()` or `tc_dwc_g210_config_40_bit()`. The OF table matches `snps,g210-tc-6.00-20bit` and `snps,g210-tc-6.00-40bit`.

## Control Flow
Probe uses `of_match_node()` to retrieve the variant ops from the OF match table, then calls `ufshcd_pltfrm_init()`. Remove delegates to `ufshcd_pltfrm_remove()`. Runtime and system sleep callbacks are the generic UFSHCD platform PM functions.

## Dependencies
The driver depends on OF, platform devices, the UFS platform helper, DWC link-startup helpers, and the shared G210 PHY setup functions. It expects the device-tree compatible to encode the RMMI width.

## Integration Points
It is built by `CONFIG_SCSI_UFS_DWC_TC_PLATFORM` with `ufshcd-dwc.o` and `tc-dwc-g210.o`. It integrates with device tree via the OF match table and with UFSHCD via `ufs_hba_variant_ops`.

## Risks
Probe assumes a matching OF entry and directly dereferences `of_id->data`; malformed binding coverage would cause problems before generic UFSHCD sees the device. Width selection is static per compatible, so incorrect DT strings produce wrong MPHY programming.

## Test/Build Signals
Build coverage comes from enabling `SCSI_UFS_DWC_TC_PLATFORM`. Runtime signals are successful OF match, `ufshcd_pltfrm_init()` success, and G210 configuration messages from the shared 20-bit or 40-bit setup path.
