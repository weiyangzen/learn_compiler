# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8723cs.c

## Purpose

`rtw8723cs.c` is the SDIO bus glue module for Realtek RTL8723CS devices. It matches the SDIO device ID, associates the device with `rtw8703b_hw_spec`, and delegates all probe/remove/shutdown behavior to common `rtw88` SDIO helpers.

## Important APIs/Data Structures

- `rtw_8723cs_id_table[]` contains one `SDIO_DEVICE()` match for `SDIO_VENDOR_ID_REALTEK` and `SDIO_DEVICE_ID_REALTEK_RTW8723CS`, with `.driver_data` pointing to `rtw8703b_hw_spec`.
- `rtw_8723cs_driver` is a `struct sdio_driver` that uses `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, and `rtw_sdio_pm_ops`.
- `MODULE_DEVICE_TABLE(sdio, ...)` exposes modalias data for automatic module loading.
- `module_sdio_driver()` provides module init/exit boilerplate.

## Control Flow

When the kernel SDIO core detects a matching device, it loads this module and calls `rtw_sdio_probe()`. The common SDIO probe retrieves `driver_data`, sees the 8703B chip descriptor, and continues with shared `rtw88` initialization. Remove, shutdown, and power-management operations are delegated unchanged to the SDIO core helpers.

## Dependencies

The file depends on Linux SDIO and module headers, common `rtw88` definitions in `main.h`, the 8703B chip descriptor in `rtw8703b.h`, and common SDIO support in `sdio.h`.

## Integration Points

This module is the entry point that binds RTL8723CS hardware to the 8703B chip implementation. It does not program hardware directly; all chip behavior comes from `rtw8703b_hw_spec` and all bus behavior from common SDIO support.

## Risks

- Binding RTL8723CS to `rtw8703b_hw_spec` is intentional but easy to misread; changing it to an 8723D descriptor would alter firmware, tables, and calibration behavior.
- Missing or incorrect SDIO IDs prevent autoload/probe.
- The file relies completely on common SDIO callbacks handling suspend/resume and shutdown correctly.

## Test/Build Signals

Build signals include module compilation and valid SDIO modalias generation. Runtime signals include automatic module load for RTL8723CS, successful `rtw_sdio_probe()`, firmware load through 8703B chip info, and clean remove/shutdown paths.
