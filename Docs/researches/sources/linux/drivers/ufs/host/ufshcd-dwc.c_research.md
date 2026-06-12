# Research: sources/linux/drivers/ufs/host/ufshcd-dwc.c

## Purpose
This file provides shared Synopsys DesignWare UFS host helper logic. It programs DME attributes, sets the DWC clock divider before link startup, verifies link state, and configures local and peer UniPro CPort connection attributes.

## Important APIs and Data Structures
The exported helpers are `ufshcd_dwc_dme_set_attrs()` and `ufshcd_dwc_link_startup_notify()`. The DME attribute table type is `struct ufshcd_dme_attr_val` from `ufshcd-dwc.h`. Internal helpers include `ufshcd_dwc_program_clk_div()`, `ufshcd_dwc_link_is_up()`, and `ufshcd_dwc_connection_setup()`.

## Control Flow
`ufshcd_dwc_link_startup_notify()` is intended to be installed as a variant `link_startup_notify` callback. On `PRE_CHANGE`, it writes `DWC_UFS_REG_HCLKDIV_DIV_125` to the DWC HCLK divider and calls the variant PHY initialization hook. On `POST_CHANGE`, it reads `VS_POWERSTATE`, marks the link active if up, and writes a fixed sequence of local and peer CPort DME attributes to establish the application connection.

## Dependencies
The file depends on UFSHCD DME accessors, UniPro attribute constants, `ufshcd-dwc.h`, and DWC-specific register constants in `ufshci-dwc.h`.

## Integration Points
Other DWC-based UFS host drivers can reuse these exported helpers in their variant ops instead of duplicating link startup and connection setup. The helper still calls `ufshcd_vops_phy_initialization()`, allowing SoC-specific PHY programming to remain in the consuming driver.

## Risks
The clock divider is hard-coded to the 125 MHz value and may be wrong for designs requiring a different host clock. Link-up detection ignores the return status of `ufshcd_dme_get()` and relies on the read value. The fixed CPort setup assumes a conventional UFS device/application connection and may not fit customized hardware.

## Test and Build Signals
Build requires DWC helper compilation with UFSHCD and UniPro headers. Runtime signals include successful PRE link startup PHY initialization, `VS_POWERSTATE` reporting link up, no connection setup DME failures, and consumers resolving the exported symbols.
