# Research: sources/linux/drivers/ufs/host/ufshcd-dwc.h

## Purpose
This header exposes shared Synopsys DesignWare UFS helper declarations and DWC MPHY/RMMI attribute constants.

## Important APIs and Data Structures
It defines RMMI attribute constants such as `CBREFCLKCTRL2`, `CBCRCTRL`, and `CBCREG*`; MPHY state attributes `MTX_FSM_STATE` and `MRX_FSM_STATE`; lane-indexed MPHY register macros like `RX_OVRD_IN_1(n)` and `FW_CALIB_CCFG(n)`; RX/TX FSM state enums; and `struct ufshcd_dme_attr_val`. It declares `ufshcd_dwc_link_startup_notify()` and `ufshcd_dwc_dme_set_attrs()`.

## Control Flow
There is no executable control flow. Consumers build arrays of `struct ufshcd_dme_attr_val` and pass them to `ufshcd_dwc_dme_set_attrs()`, or install `ufshcd_dwc_link_startup_notify()` as a UFSHCD variant callback.

## Dependencies
The header includes `<ufs/ufshcd.h>` for `struct ufs_hba` and notification enum definitions. It is designed for DWC-based host drivers and the companion implementation in `ufshcd-dwc.c`.

## Integration Points
It forms the reusable interface between DWC helper code and SoC-specific DWC UFS host drivers. The constants also support drivers that need direct DME programming of common DWC MPHY attributes.

## Risks
The register and attribute values are hardware-specific; using them on non-DWC or incompatible DWC revisions can misconfigure the PHY. The helper declarations are exported symbols, so signature changes would affect all DWC consumers.

## Test and Build Signals
Build validation is successful compilation of `ufshcd-dwc.c` and any DWC consumer. Runtime validation comes from link startup success, DME attribute programming success, and correct FSM state interpretation when used by platform-specific code.
