# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalPwrSeqCmd.c

## Purpose
Implements the generic Realtek power sequence command parser used by RTL8723/RTL8188E-family chips. It walks a hardware-provided power sequence array and applies matching read/write/poll/delay/end commands for the current cut, fab, and interface.

## Important APIs and Data Structures
The single public API is `HalPwrSeqCmdParsing(struct adapter *padapter, u8 CutVersion, u8 FabVersion, u8 InterfaceType, struct wlan_pwr_cfg PwrSeqCmd[])`. It consumes `struct wlan_pwr_cfg` records through macros such as `GET_PWR_CFG_FAB_MASK`, `GET_PWR_CFG_CUT_MASK`, `GET_PWR_CFG_INTF_MASK`, `GET_PWR_CFG_CMD`, `GET_PWR_CFG_BASE`, `GET_PWR_CFG_OFFSET`, `GET_PWR_CFG_MASK`, and `GET_PWR_CFG_VALUE`.

## Control Flow
The parser loops over `PwrSeqCmd` until it sees `PWR_CMD_END`. It first filters each command by fab, cut, and interface masks. `PWR_CMD_WRITE` reads the target byte, masks in the requested value, and writes it back through either SDIO local CMD52 helpers or normal system register I/O. `PWR_CMD_POLLING` repeatedly reads the masked value until it matches or a 5000-iteration timeout occurs, delaying 10 microseconds between misses. `PWR_CMD_DELAY` delays in microseconds or milliseconds depending on the command value. `PWR_CMD_READ` is a no-op.

## Dependencies
The file includes `drv_types.h` and `HalPwrSeqCmd.h`. It depends on adapter register I/O helpers `rtw_read8`/`rtw_write8`, SDIO local access helpers, delay helpers, power command enums, and power command field-extraction macros.

## Integration Points
Called by chip power-on/off, suspend/resume, and low-power transition code that supplies generated `wlan_pwr_cfg` sequences. It is interface-aware and directly handles SDIO-local versus system-register address spaces.

## Risks
The loop relies on a valid terminating `PWR_CMD_END`; malformed arrays can run indefinitely or out of bounds. `pollingCount` is not reset per polling command, so multiple polling commands share the same timeout budget. `PWR_CMD_READ` does nothing, so any sequence expecting side effects from read commands would not get them. Polling failures return false without cleanup.

## Test and Build Signals
Build signals are resolved power-sequence macros and SDIO/register helpers. Runtime signals include successful completion of known power sequences, no polling timeout on autoload or power state bits, and correct behavior for both SDIO local and normal register writes.
