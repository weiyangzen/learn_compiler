# Research: sources/linux/drivers/net/wireless/realtek/rtw88/sdio.h

## Purpose
This header defines the rtw88 SDIO address map, SDIO-local interrupt/status registers, TX/RX FIFO command address encodings, block/alignment constants, SDIO private state structures, PM ops export, and SDIO lifecycle prototypes.

## Important APIs/Data Structures
- Address-domain constants include `SDIO_LOCAL_OFFSET`, `WLAN_IOREG_OFFSET`, firmware FIFO, TX queue FIFO offsets, and RX FIFO offset.
- Register masks define HIMR/HISR interrupt bits, HCPWM/HRPWM power registers, indirect register config bits, and command address fields for MAC/local/TXFF/RXFF.
- `RTW_SDIO_BLOCK_SIZE`, `RTW_SDIO_ADDR_RX_RX0FF_GEN()`, and `RTW_SDIO_DATA_PTR_ALIGN` define transfer granularity and alignment.
- `struct rtw_sdio` holds SDIO transport state; `struct rtw_sdio_tx_data` and `struct rtw_sdio_work_data` are SKB/workqueue helpers.
- `rtw_sdio_probe()`, `rtw_sdio_remove()`, and `rtw_sdio_shutdown()` are exported to chip glue modules.

## Control Flow
The header has no executable flow. Its constants guide `sdio.c` when converting register addresses, configuring interrupts, selecting TX FIFO addresses, and aligning TX/RX buffers.

## Dependencies
It forward-declares `struct sdio_func` and `struct sdio_device_id`, relies on Linux bit macros, and expects rtw88 queue constants such as `RTK_MAX_TX_QUEUE_NUM` to be available through common includes.

## Integration Points
Chip SDIO glue includes this header for probe/remove/shutdown and PM ops. The common SDIO implementation uses the register definitions to implement the `rtw_hci_ops` register and data paths.

## Risks
Incorrect command address masks or FIFO constants break all SDIO IO. The inline `rtw_sdio_is_sdio30_supported()` assumes `rtwdev->priv` is a valid `struct rtw_sdio`, so it is only safe after SDIO probe initialization.

## Test/Build Signals
Build signals are successful inclusion by SDIO chip modules and `sdio.c`. Runtime signals are correct interrupt masking/status clearing, TX queue routing, RX FIFO reads, and SDIO3/direct-vs-indirect behavior.
