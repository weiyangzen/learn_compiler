# Research: sources/linux/drivers/staging/rtl8723bs/include/sdio_hal.h

## Purpose
Declares the SDIO HAL interrupt and operation setup entry points for the RTL8723BS adapter.

## Important APIs/Data Structures
Functions are `sd_int_isr`, `sd_int_dpc`, and `rtw_set_hal_ops`.

## Control Flow
The SDIO interrupt service routine detects/acknowledges interrupt status, deferred procedure handling performs heavier interrupt work, and `rtw_set_hal_ops` installs chip-specific HAL callbacks into the adapter.

## Dependencies
Depends on `struct adapter` and SDIO/HAL implementation types outside the header.

## Integration Points
Connects SDIO bus interrupt handling with generic HAL operation dispatch, `sdio_ops.h` interrupt enable/disable helpers, and `hal_intf.h` operation wrappers.

## Risks
ISR/DPC split must avoid doing blocking work in interrupt context. HAL ops must be installed before generic HAL wrappers are called.

## Test/Build Signals
Runtime signals include interrupts firing, DPC processing RX/TX/C2H events, and adapter initialization successfully installing HAL ops.
