# Research: sources/linux/drivers/ufs/host/tc-dwc-g210.c

## Purpose
This shared Synopsys G210 test-chip helper programs MPHY/DME attributes for 20-bit and 40-bit RMMI configurations. It is used by both PCI and platform G210 glue drivers.

## Important APIs/Data Structures
The exported APIs are `tc_dwc_g210_config_40_bit()` and `tc_dwc_g210_config_20_bit()`. Internally, static arrays of `struct ufshcd_dme_attr_val` define register/MIB programming sequences consumed by `ufshcd_dwc_dme_set_attrs()`. Helpers split 20-bit setup into common, lane0, and lane1 configuration.

## Control Flow
The 40-bit path applies one attribute table, then writes `VS_MPHYCFGUPDT` to commit the shadow bank and `VS_DEBUGOMC` for debug OMC configuration. The 20-bit path applies common attributes, configures lane0, conditionally configures lane1 after reading `PA_AVAILRXDATALANES` and `PA_AVAILTXDATALANES`, then performs the same commit/debug steps. Any failed DME operation short-circuits the sequence.

## Dependencies
The file depends on UFSHCD DME accessors, UniPro MIB definitions, DesignWare-specific DME batch helper APIs, and vendor attributes from `ufshci-dwc.h`. It exports symbols for sibling glue objects in the same Kbuild configuration.

## Integration Points
`tc-dwc-g210-pci.c` selects these functions with a module parameter, while `tc-dwc-g210-pltfrm.c` selects them from OF compatible data. The functions plug into `ufs_hba_variant_ops.phy_initialization`.

## Risks
The programming tables are hardware-specific magic values with little runtime validation. One lane1 TX entry uses `SELIND_LN0_TX` for `DITHERCTRL2` in the lane1 table, which may be intentional shared state or a lane-index hazard. The functions ignore return values from lane-count reads, so failed reads can make lane1 setup silently skip or misbehave.

## Test/Build Signals
Build requires the corresponding PCI or platform G210 config. Runtime signals include the `Configuring Test Chip 20-bit/40-bit RMMI` log, no `Configuration failed` message, successful DME attribute writes, and link startup completing after the PHY initialization callback.
