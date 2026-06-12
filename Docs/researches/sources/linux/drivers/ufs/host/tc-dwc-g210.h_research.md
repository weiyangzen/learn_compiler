# Research: sources/linux/drivers/ufs/host/tc-dwc-g210.h

## Purpose
This header declares the shared Synopsys G210 MPHY configuration entry points used by the PCI and platform glue drivers.

## Important APIs/Data Structures
It forward-declares `struct ufs_hba` and declares `tc_dwc_g210_config_40_bit(struct ufs_hba *hba)` and `tc_dwc_g210_config_20_bit(struct ufs_hba *hba)`. There are no data structures beyond the include guard.

## Control Flow
The header has no control flow. It allows callers to assign either configuration function to `ufs_hba_variant_ops.phy_initialization`.

## Dependencies
The only direct dependency is knowledge that `struct ufs_hba` exists elsewhere. Implementation dependencies live in `tc-dwc-g210.c`.

## Integration Points
Both `tc-dwc-g210-pci.c` and `tc-dwc-g210-pltfrm.c` include this header, and the Makefile ensures those objects are linked with `tc-dwc-g210.o`.

## Risks
Prototype drift between this header and the implementation would break the two glue drivers. Since the functions are exported from the C file, changing names or signatures affects module linkage.

## Test/Build Signals
The main signal is compile/link success for `CONFIG_SCSI_UFS_DWC_TC_PCI` and `CONFIG_SCSI_UFS_DWC_TC_PLATFORM`. Undefined references to `tc_dwc_g210_config_*` would indicate Makefile or declaration mismatch.
