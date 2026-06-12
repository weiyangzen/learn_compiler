# Research: sources/linux/drivers/ufs/host/ufs-rockchip.h

## Purpose
This header provides Rockchip RK3576 UFS host constants and private state used by `ufs-rockchip.c` for MPHY DME attributes, lane selectors, MPHY register offsets, and simple MMIO access.

## Important APIs and Data Structures
`struct ufs_rockchip_host` holds the UFS HBA pointer, mapped system/PHY/MPHY bases, reset GPIO, reset control, reference clock, bulk clocks, and capability storage. The header defines selector constants for TX/RX lanes, vendor DME attributes such as `VND_TX_CLK_PRD`, MPHY register offsets such as `CMN_REG23` and `TRSV0_REG14`, `MPHY_CFG` enable/disable values, and MMIO macros `ufs_sys_writel()`, `ufs_sys_readl()`, `ufs_sys_set_bits()`, and `ufs_sys_ctrl_clr_bits()`.

## Control Flow
There is no standalone execution. `ufs-rockchip.c` uses the constants while entering MPHY configuration mode, programming per-lane TX/RX values, toggling common and transceiver registers, and controlling link startup attributes. The private state is allocated during variant init and retrieved through `ufshcd_get_variant()` in callbacks.

## Dependencies
The header assumes Linux MMIO accessors and UFSHCD context from the including C file. It is specific to the Rockchip host implementation and is not a public subsystem interface.

## Integration Points
The constants bridge the UFSHCD callback flow to Rockchip MPHY hardware. `struct ufs_rockchip_host` is the state object passed implicitly through `ufshcd_set_variant()` and consumed by reset, PHY initialization, device reset, and PM code.

## Risks
The macros are thin wrappers around raw MMIO and do not validate register ranges or ordering. Register offsets and DME values are fixed for the supported RK3576 path; reusing them for another Rockchip SoC without review could misprogram the PHY. The `caps` field is present but not materially used in the current C file.

## Test and Build Signals
Build signals are successful compilation of `ufs-rockchip.c` with all constants resolved. Runtime validation comes from successful MPHY programming, stable two-lane link startup, and absence of register-access faults from the mapped `mphy` base.
