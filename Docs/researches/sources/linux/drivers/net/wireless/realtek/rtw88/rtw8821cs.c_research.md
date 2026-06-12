# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8821cs.c

## Purpose

`rtw8821cs.c` is the SDIO bus binding module for RTL8821CS devices. It publishes the SDIO device ID, attaches the shared RTL8821C hardware specification, and routes bus lifecycle operations to the common rtw88 SDIO implementation.

## Important APIs/data structures

- `rtw_8821cs_id_table[]`: `struct sdio_device_id` table matching `SDIO_VENDOR_ID_REALTEK` and `SDIO_DEVICE_ID_REALTEK_RTW8821CS`, with `.driver_data` set to `&rtw8821c_hw_spec`.
- `MODULE_DEVICE_TABLE(sdio, rtw_8821cs_id_table)`: exports SDIO modalias data.
- `rtw_8821cs_driver`: `struct sdio_driver` using `KBUILD_MODNAME`, `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, the ID table, and `rtw_sdio_pm_ops`.
- `module_sdio_driver(rtw_8821cs_driver)`: generates module registration boilerplate.

## Control flow

The kernel SDIO core matches the ID table and invokes `rtw_sdio_probe`. The probe receives the matched ID, whose `driver_data` points at `rtw8821c_hw_spec`. Remove, shutdown, and power-management events are forwarded directly to common rtw88 SDIO callbacks.

## Dependencies

The file includes SDIO/MMC ID definitions, module infrastructure, and local `main.h`, `rtw8821c.h`, and `sdio.h`. It depends on the common SDIO transport layer and the shared RTL8821C chip metadata.

## Integration points

This module integrates RTL8821CS hardware with the Linux SDIO driver model. The device table supports module autoloading, while `rtw8821c_hw_spec` connects the SDIO transport to RTL8821C-specific firmware, tables, RF paths, and operations.

## Risks

- ID-table accuracy is critical; a wrong vendor/device pair blocks probing or binds unintended hardware.
- SDIO power-management behavior is entirely delegated to common callbacks, so chip-specific quirks must be represented in the shared hardware spec or common SDIO code.
- The file has no local validation around `driver_data`; a bad pointer would fail later in the common probe path.

## Test/build signals

Build should compile the SDIO module and resolve `rtw8821c_hw_spec` plus rtw88 SDIO callbacks. Runtime signals include SDIO modalias autoloading, successful probe for `RTW8821CS`, clean remove/shutdown, and suspend/resume through `rtw_sdio_pm_ops`.
