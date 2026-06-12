# Research: sources/linux/drivers/net/wireless/realtek/rtw88/rtw8723ds.c

## Purpose

`rtw8723ds.c` is the SDIO bus glue module for Realtek RTL8723DS devices. It matches 1-antenna and 2-antenna SDIO IDs, associates both with `rtw8723d_hw_spec`, and delegates bus operations to common `rtw88` SDIO support.

## Important APIs/Data Structures

- `rtw_8723ds_id_table[]` matches `SDIO_DEVICE_ID_REALTEK_RTW8723DS_1ANT` and `SDIO_DEVICE_ID_REALTEK_RTW8723DS_2ANT`, with `.driver_data` pointing to `rtw8723d_hw_spec`.
- `rtw_8723ds_driver` is a `struct sdio_driver` using `rtw_sdio_probe`, `rtw_sdio_remove`, `rtw_sdio_shutdown`, and `rtw_sdio_pm_ops`.
- `MODULE_DEVICE_TABLE(sdio, ...)` enables module autoload for matching SDIO devices.
- `module_sdio_driver()` registers/unregisters the SDIO driver.

## Control Flow

On SDIO match, the kernel invokes `rtw_sdio_probe()`. The common SDIO layer extracts `rtw8723d_hw_spec` and performs the shared `rtw88` bring-up using SDIO transport callbacks and 8723D chip ops. Removal, shutdown, and PM are delegated to common SDIO helpers.

## Dependencies

The file depends on Linux MMC/SDIO and module headers, common driver state in `main.h`, the RTL8723D chip descriptor in `rtw8723d.h`, and SDIO transport support in `sdio.h`.

## Integration Points

This module binds RTL8723DS variants to the shared 8723D chip implementation. Antenna-specific distinction is only in the SDIO ID table; deeper RFE/antenna behavior is handled through efuse/chip/coexistence code.

## Risks

- Omitting one of the SDIO IDs would leave a device variant unsupported.
- Both variants share the same chip descriptor, so any needed antenna-specific behavior must be derived later from efuse or hardware state.
- All bus lifecycle behavior depends on common SDIO code.

## Test/Build Signals

Build validates SDIO symbols and modalias generation. Runtime signals include binding for both 1ANT and 2ANT IDs, successful firmware load, network interface creation, suspend/resume, and shutdown/remove behavior.
