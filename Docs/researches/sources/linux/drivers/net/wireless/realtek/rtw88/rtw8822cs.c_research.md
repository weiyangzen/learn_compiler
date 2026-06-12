# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822cs.c

## Purpose
This file is the SDIO glue module for RTL8822CS devices. It maps the Realtek SDIO device ID to the shared RTL8822C chip descriptor and delegates all runtime handling to the rtw88 SDIO transport.

## Important APIs/Data Structures
- `rtw_8822cs_id_table` matches `SDIO_VENDOR_ID_REALTEK` and `SDIO_DEVICE_ID_REALTEK_RTW8822CS`.
- The ID entry stores `&rtw8822c_hw_spec` in `driver_data`.
- `rtw_8822cs_driver` is a `struct sdio_driver` with `probe`, `remove`, `shutdown`, `id_table`, and PM ops.
- `MODULE_DEVICE_TABLE(sdio, ...)` supplies modalias data.

## Control Flow
`module_sdio_driver()` registers the SDIO driver. The MMC/SDIO core matches a function, calls `rtw_sdio_probe`, and later routes removal, shutdown, and suspend/resume to the shared SDIO implementation through this driver structure.

## Dependencies
The file depends on Linux MMC/SDIO and module headers, `main.h` for common rtw88 types, `rtw8822c.h` for chip data, and `sdio.h` for the SDIO probe/remove/shutdown and PM symbols.

## Integration Points
It connects RTL8822C chip support to the SDIO bus. Integration is intentionally thin: the transport behavior, IRQ handling, register access, TX/RX queues, and PM are implemented in `sdio.c`.

## Risks
Incorrect ID mapping or missing SDIO ID definitions would prevent autoload/probe. Because the file has no custom probe wrapper, any SDIO transport API signature change immediately affects this module.

## Test/Build Signals
Signals include successful SDIO module build, modalias generation, probe on RTL8822CS hardware, and suspend/resume reaching `rtw_sdio_pm_ops` without losing device state.
