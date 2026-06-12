# Research: sources/linux/drivers/staging/rtl8723bs/include/rtl8723b_spec.h

## Purpose
Defines RTL8723B register offsets and interrupt/status bit masks used by HAL, SDIO, power, RX/TX DMA, and WMAC configuration code.

## Important APIs/Data Structures
Important register constants cover system configuration (`REG_RSV_CTRL_8723B`, `REG_HSISR_8723B`, `REG_HIMR0_8723B`), firmware/C2H mailboxes (`REG_C2HEVT_CMD_ID_8723B`, `REG_HMEBOX_EXT*`), RXDMA/TXDMA/protocol/EDCA/WMAC registers, SDIO power mode register `SDIO_REG_HCPWM1_8723B`, EEPROM RF gain offsets, and interrupt masks `IMR_*_8723B`. `MASK_HSISR_CLEAR`, `BIT_USB_RXDMA_AGG_EN`, `RXDMA_AGG_MODE_EN`, and `BIT_BCN_PORT_SEL` define specific bit operations.

## Control Flow
HAL code uses these constants to read/write MAC registers during init, interrupt enable/disable, DMA setup, beacon handling, C2H processing, and power-mode transitions. The header itself is a map, not executable flow.

## Dependencies
Depends on shared `BIT*` macros and low-level read/write APIs from `rtw_io.h`/`sdio_ops.h`.

## Integration Points
Consumed by `rtl8723b_hal.h`, `rtl8723b_xmit.h`, SDIO interrupt code, and power sequence handling. It anchors symbolic register names to numeric offsets.

## Risks
Register definitions must match the 8723B datasheet. Some sections list PCIe registers even though this driver is SDIO; callers must avoid inappropriate interface blocks. Interrupt mask mistakes can drop or flood interrupts.

## Test/Build Signals
Build signal is macro availability. Runtime signals include correct interrupt handling, C2H event reads, DMA setup, and power-mode register behavior.
