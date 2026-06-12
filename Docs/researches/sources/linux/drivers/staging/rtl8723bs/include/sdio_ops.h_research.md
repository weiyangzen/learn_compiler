# Research: sources/linux/drivers/staging/rtl8723bs/include/sdio_ops.h

## Purpose
Declares SDIO bus operation setup, local register access, interrupt control, IPS status query, and TX buffer status helpers.

## Important APIs/Data Structures
Includes `sdio_ops_linux.h`. APIs include `sdio_set_intf_ops`, local CMD52 byte read/write, `sdio_local_read`, `sdio_local_write`, `_sdio_read32`, `_sdio_write32`, `sd_int_hdl`, `CheckIPSStatus`, `InitInterrupt8723BSdio`, `InitSysInterrupt8723BSdio`, `EnableInterrupt8723BSdio`, `DisableInterrupt8723BSdio`, `HalQueryTxBufferStatus8723BSdio`, and `HalQueryTxOQTBufferStatus8723BSdio`.

## Control Flow
Probe initializes the `_io_ops` table with SDIO functions, configures system and normal interrupts, and enables them. Runtime code uses local read/write helpers for SDIO-local registers, handles interrupts, checks IPS state, and queries TX page/OQT buffer status to update transmit scheduling.

## Dependencies
Depends on `sdio_ops_linux.h`, `struct adapter`, `struct _io_ops`, and SDIO Linux command helpers.

## Integration Points
Provides the bus implementation for `rtw_io.h`, HAL SDIO resource management in `hal_sdio.h`, interrupt handling in `sdio_hal.h`, and TX queue management.

## Risks
CMD52/local accesses and 32-bit accesses must use correct SDIO address domains. Interrupt masking during suspend/IPS must be ordered correctly. TX buffer status must stay synchronized with HAL accounting.

## Test/Build Signals
Runtime signals include successful SDIO register reads/writes, interrupt enable/disable, IPS status checks, and accurate TX buffer/OQT reports under load.
