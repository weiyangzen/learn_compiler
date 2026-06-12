# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8822bs.c

## Purpose
This file is the SDIO module wrapper for Realtek RTL8822BS devices. It maps the Realtek SDIO vendor/device ID to the shared RTL8822B hardware specification and delegates probing, removal, shutdown, and power management to the common `rtw88` SDIO transport layer.

## Important APIs/Data Structures
- `rtw_8822bs_id_table` is a `struct sdio_device_id` array containing `SDIO_VENDOR_ID_REALTEK` and `SDIO_DEVICE_ID_REALTEK_RTW8822BS`.
- `.driver_data = (kernel_ulong_t)&rtw8822b_hw_spec` passes the common RTL8822B chip definition to the SDIO probe helper.
- `rtw_8822bs_driver` is a `struct sdio_driver` with common `rtw_sdio_*` callbacks.
- `module_sdio_driver(rtw_8822bs_driver)` supplies module registration boilerplate.
- `MODULE_DEVICE_TABLE(sdio, ...)` exports the modalias data used for autoloading.

## Control Flow
On SDIO device match, the kernel invokes `rtw_sdio_probe`, which consumes the chip specification from `driver_data` and performs the actual `rtw88` device setup. Removal and shutdown are forwarded to `rtw_sdio_remove` and `rtw_sdio_shutdown`. Runtime power management is attached through `.drv.pm = &rtw_sdio_pm_ops`.

## Dependencies
The file depends on Linux MMC/SDIO headers, the module framework, and local `main.h`, `rtw8822b.h`, and `sdio.h`. It assumes the shared RTL8822B chip spec and SDIO transport functions are available at link time.

## Integration Points
This wrapper is the SDIO binding layer for RTL8822B-family hardware. It integrates with the common `rtw88` core through `rtw8822b_hw_spec` and with the Linux SDIO bus through `struct sdio_driver`, modalias generation, and PM callbacks.

## Risks
The most likely risks are incorrect SDIO ID binding or stale `driver_data`, either of which can prevent autoload or initialize the wrong hardware profile. Since all lifecycle callbacks are shared helpers, regressions in the SDIO core can surface here even though this file does not contain transport logic.

## Test/Build Signals
Build signals are successful module compilation and generated SDIO aliases. Runtime signals include module autoload for RTL8822BS SDIO devices, successful `rtw_sdio_probe`, clean suspend/resume behavior through `rtw_sdio_pm_ops`, and clean shutdown/removal without dangling SDIO resources.
