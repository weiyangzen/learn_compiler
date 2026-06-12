# Research: sources/linux/drivers/ufs/host/ufs-amd-versal2.c

## Purpose
This driver adds AMD Versal Gen 2 platform support on top of UFSHCD platform and DesignWare helpers. It manages host/PHY resets, ZynqMP firmware handshakes, MPHY calibration values, DWC HCLKDIV setup, PHY enable sequencing, and power-mode rate selection.

## Important APIs/Data Structures
`struct ufs_versal2_host` stores the `ufs_hba`, host and PHY reset controls, host clock, and four calibration bytes. `ufs_versal2_phy_reg_read()` and `ufs_versal2_phy_reg_write()` tunnel PHY register accesses through DME attributes such as `CBCREGADDRLSB`, `CBCREGWRLSB`, and `VS_MPHYCFGUPDT`. `ufs_versal2_hba_vops` provides `.init`, `.link_startup_notify`, `.hce_enable_notify`, and `.pwr_change_notify`.

## Control Flow
Initialization allocates host state, records the `core` clock rate, acquires/asserts resets, asks firmware to bypass SRAM, deasserts host reset, fetches calibration values, and sets a UniPro-timeout quirk. Host-controller enable POST_CHANGE runs `ufs_versal2_phy_init()`, which waits for firmware config readiness, applies RMMI DME attributes, deasserts PHY reset, waits for SRAM initialization, programs calibration/AFE bits, enables MPHY, and polls TX/RX FSM states. Link startup PRE_CHANGE writes DWC HCLKDIV; POST_CHANGE delegates to DWC startup notify. Power-change PRE_CHANGE may downgrade uncalibrated parts to slow mode, otherwise selects HS rate and toggles RX override/ack per lane before optional initial adapt.

## Dependencies
The driver depends on platform devices, reset controls named `host` and `phy`, clock-list entry `core`, ZynqMP firmware APIs, UFS DWC headers, UniPro MIB definitions, and generic UFSHCD platform probing.

## Integration Points
It is selected by `CONFIG_SCSI_UFS_AMD_VERSAL2`, built with `ufshcd-dwc.o`, matches `amd,versal2-ufs`, and calls `ufshcd_pltfrm_init()`.

## Risks
Firmware calls are hard requirements; failures abort init or PHY setup. Several polling loops can wait up to `TIMEOUT_MICROSEC` with micro-sleeps. Calibration value zeroes trigger slow-mode fallback, so firmware data quality directly affects negotiated performance. Reset ordering is hardware-sensitive.

## Test/Build Signals
Build with `SCSI_UFS_AMD_VERSAL2`. Runtime signals include successful reset acquisition, firmware SRAM/config readiness, no `Phy init failed`, valid TX/RX FSM states, and successful HS power negotiation on calibrated silicon.
