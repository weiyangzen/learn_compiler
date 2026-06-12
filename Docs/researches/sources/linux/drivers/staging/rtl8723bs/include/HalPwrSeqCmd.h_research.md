# Research: sources/linux/drivers/staging/rtl8723bs/include/HalPwrSeqCmd.h

## Purpose
This header defines the encoded power-sequence command format used to run RTL8723BS card-enable, card-disable, and low-power state transitions. It supplies command/base/interface/fab/cut constants, the `struct wlan_pwr_cfg` layout, field extractors, and the `HalPwrSeqCmdParsing()` prototype.

## Important APIs and Data Structures
Important constants include `PWR_CMD_READ`, `PWR_CMD_WRITE`, `PWR_CMD_POLLING`, `PWR_CMD_DELAY`, `PWR_CMD_END`, `PWR_BASEADDR_MAC`, `PWR_BASEADDR_SDIO`, `PWR_INTF_SDIO_MSK`, `PWR_INTF_ALL_MSK`, `PWR_FAB_ALL_MSK`, `PWR_CUT_TESTCHIP_MSK`, and `PWR_CUT_ALL_MSK`. `struct wlan_pwr_cfg` stores register offset, cut mask, fab mask, interface mask, base selector, command, mask, and value. `GET_PWR_CFG_*` macros expose encoded fields. The parser API is `HalPwrSeqCmdParsing(struct adapter *, u8 CutVersion, u8 FabVersion, u8 InterfaceType, struct wlan_pwr_cfg PwrCfgCmd[])`.

## Control Flow
The header itself has no implementation. Its comments define the intended interpreter behavior: reads mask register values, writes update masked bits, polling loops until masked values match or timeout, delays wait in microseconds or milliseconds, and end terminates the sequence.

## Dependencies
The header includes `drv_types.h`, so it depends on `struct adapter` and the driver type stack. It is consumed by SDIO HAL initialization code that passes SDIO interface masks and RTL8723B power-flow arrays to the parser.

## Integration Points
`sdio_halinit.c` calls `HalPwrSeqCmdParsing()` from `CardEnable()` and `CardDisableRTL8723BSdio()` with `rtl8723B_card_enable_flow`, `rtl8723B_enter_lps_flow`, and `rtl8723B_card_disable_flow`. Those calls gate MAC power-control state and determine whether CMD53 can be used.

## Risks
The bitfield layout of `struct wlan_pwr_cfg` is ABI-like for generated/static power tables. Changing field order or width would corrupt all sequence decoding. Parser callers must pass the correct cut, fab, and interface masks or commands may be skipped. Polling commands need sane timeouts in the implementation to avoid hangs.

## Test and Build Signals
Build signals include power-flow arrays and parser definitions accepting this structure. Runtime signals include successful card enable before firmware download, successful low-power/card-disable flows, correct MAC power-control flag transitions, and no stuck polling during suspend/resume or unload.
