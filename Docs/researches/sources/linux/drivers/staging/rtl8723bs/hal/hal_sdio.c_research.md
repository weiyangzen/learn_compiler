# Research: sources/linux/drivers/staging/rtl8723bs/hal/hal_sdio.c

## Purpose
Tracks SDIO transmit FIFO page availability and computes per-queue maximum transmit lengths for RTL8723BS.

## Important APIs/Data Structures
Key APIs are `rtw_hal_sdio_max_txoqt_free_space`, `rtw_hal_sdio_query_tx_freepage`, `rtw_hal_sdio_update_tx_freepage`, `rtw_hal_set_sdio_tx_max_length`, and `rtw_hal_get_sdio_tx_max_length`. State is held in `struct hal_com_data` fields `SdioTxOQTMaxFreeSpace`, `SdioTxFIFOFreePage`, and `sdio_tx_max_len`; queue indexes include high, middle, low, and public queues.

## Control Flow
The free-space getter clamps OQT free space to a minimum of 8. Query combines dedicated queue pages with public queue pages. Update consumes dedicated pages first and falls back to public pages. Max-length setup splits public pages across high, normal, and low queues, multiplies by the HAL TX page size, then clamps to `MAX_XMITBUF_SZ`. Lookup maps a queue index to a device id and returns the corresponding max length.

## Dependencies
Includes `drv_types.h` and `hal_data.h`; depends on `rtw_hal_get_def_var`, `ffaddr2deviceId`, SDIO queue constants, and `MAX_XMITBUF_SZ`.

## Integration Points
Used by SDIO transmit scheduling to decide whether enough pages are available and how much data can be sent per queue.

## Risks
The free-page update has commented-out locking, so callers must serialize access or accept races. Underflow is possible if stale counts allow consuming more public pages than available.

## Test/Build Signals
Build confirms queue constants and HAL fields. Runtime signals include stable transmit under mixed queue pressure and no negative/underflow behavior in page accounting.
