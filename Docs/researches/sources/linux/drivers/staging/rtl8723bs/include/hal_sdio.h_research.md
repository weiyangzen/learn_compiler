# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_sdio.h

## Purpose
Defines HAL-level SDIO transmit-resource helpers for mapping queues to device IDs and managing page/OQT availability.

## Important APIs/Data Structures
The macro `ffaddr2deviceId(pdvobj, addr)` indexes `pdvobj->Queue2Pipe`. Functions include `rtw_hal_sdio_max_txoqt_free_space`, `rtw_hal_sdio_query_tx_freepage`, `rtw_hal_sdio_update_tx_freepage`, `rtw_hal_set_sdio_tx_max_length`, and `rtw_hal_get_sdio_tx_max_length`.

## Control Flow
TX code queries whether enough free pages exist for a target queue, updates accounting after reserving pages, and uses configured per-queue maximum transmit lengths to bound SDIO writes. The queue-to-pipe mapping feeds final SDIO address selection.

## Dependencies
Depends on `struct adapter` and a `dvobj_priv`-like object with `Queue2Pipe`. It sits above low-level `sdio_ops.h` and below generic TX code.

## Integration Points
Integrates with `rtl8723b_xmit.h` and `rtw_xmit.h` for packet scheduling and with `sdio_ops.h` for actual bus I/O. It also coordinates with HAL page boundary definitions from `rtl8723b_hal.h`.

## Risks
Free-page accounting must remain synchronized with hardware reports. Incorrect queue-to-pipe mapping or maximum length can starve queues, overrun buffers, or break QoS priority behavior.

## Test/Build Signals
Runtime signals include sustained TX without page underflow, correct behavior under high/normal/low queue load, and no SDIO write failures from oversized frames.
