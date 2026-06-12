# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192ce/reg.h

## Purpose
This header is the RTL8192CE register and bit-mask map. It names MAC, PCIe, DMA, beacon, security, EFUSE, RF/BB, rate-control, interrupt, power, and PHY status registers and exposes the bit definitions used by the hardware-control, PHY, RF, DM, LED, and descriptor code.

## Important APIs/Data Structures
The file is macro-only. It defines register offsets such as `REG_SYS_FUNC_EN`, `REG_MCUFWDL`, `REG_HIMR`, `REG_RQPN`, `REG_BCN_CTRL`, `REG_RCR`, `REG_CAMCMD`, `REG_SECCFG`, and `REG_BT_COEX_TABLE`; aliases such as `MSR`, `ISR`, and `TSFR`; media-state values; receive filter bits; interrupt bits; descriptor/rate constants; EFUSE defaults; RF register names; and extensive BB register masks such as `BRFMOD`, `BCCKEN`, `BOFDMEN`, `BLSSIREADADDRESS`, and `BLSSIREADBACKDATA`.

## Control Flow
There is no runtime flow. Runtime files use this map to form all hardware MMIO and BB/RF register operations. The macros are effectively the contract between driver logic and RTL8192CE hardware layout.

## Dependencies
The header assumes Linux `BIT()` is available from includers. It is included by almost every RTL8192CE source file and by shared `rtl8192c/phy_common.c`, so it also serves common code for this chip family.

## Integration Points
`hw.c` uses the MAC, interrupt, beacon, security, power, GPIO, EFUSE, and BT coexistence registers. `phy.c` and `phy_common.c` use BB/RF register and bit-mask names for table loading, RF serial access, bandwidth changes, and calibration. `rf.c` uses tx-power AGC and RF channel/bandwidth registers. `led.c` uses LED configuration registers. `sw.c` maps common rtlwifi abstract register slots to these concrete offsets.

## Risks
Any incorrect value in this file can cause silent hardware misprogramming. Duplicate or alias definitions, such as repeated rate-control offsets, should be treated carefully because existing code may depend on names rather than uniqueness. The file mixes MAC register offsets and BB/RF bit masks, so broad refactors risk crossing hardware domains. No type checking protects callers from using a mask with the wrong register.

## Test/Build Signals
Compilation mainly catches missing macro names, not incorrect values. Real validation requires device bring-up: firmware download, interrupt delivery, RX/TX, beaconing, encryption CAM, bandwidth changes, RF calibration, and LED behavior all depend on this map.
