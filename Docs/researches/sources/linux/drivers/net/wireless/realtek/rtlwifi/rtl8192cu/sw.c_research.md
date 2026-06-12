# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8192cu/sw.c

## Purpose
This file registers the RTL8192CU USB driver with the kernel and rtlwifi core. It defines module metadata, firmware selection, HAL operation tables, USB interface callbacks, configuration maps, USB device IDs, and probe/disconnect integration.

## Important APIs/Data Structures
Important functions are `rtl92cu_init_sw_vars`, `rtl92cu_deinit_sw_vars`, `rtl92cu_get_btc_status`, and `rtl8192cu_probe`. Key structures are `rtl8192cu_hal_ops`, `rtl92cu_mod_params`, `rtl92cu_interface_cfg`, `rtl92cu_hal_cfg`, `rtl8192c_usb_ids`, and `rtl8192cu_driver`. Module parameters are `swenc`, `debug_level`, and `debug_mask`.

## Control Flow
Module load registers `rtl8192cu_driver` through `module_usb_driver`. USB probe calls `rtl_usb_probe` with `rtl92cu_hal_cfg`. Software init allocates a firmware buffer, chooses a firmware image based on chip version, and starts asynchronous firmware loading. The HAL config maps abstract rtlwifi register/security/rate IDs to CU register bits and descriptor rates.

## Dependencies
The file depends on rtlwifi core/USB/efuse/base headers, all local CU functional headers, shared RTL8192C firmware helpers, and Linux USB module infrastructure.

## Integration Points
This is the central integration point for the rest of the CU directory: every major function from DM, HW, LED, MAC, PHY, RF, and TRX is wired into `rtl8192cu_hal_ops` or `rtl92cu_interface_cfg`. The USB ID table binds many Realtek and vendor-specific device IDs to the same HAL config.

## Risks
Firmware selection depends on chip-version bits being available before init. A wrong HAL callback or map entry can break core rtlwifi behavior broadly. The ID table is large and device-specific; additions must use the correct HAL config. Firmware buffer allocation and async request failure paths must avoid leaks.

## Test/Build Signals
Build signals are module link success and generated USB device table. Runtime signals include probe on supported USB IDs, firmware request completion, successful callback-driven hardware init, module parameter handling, and clean disconnect/deinit without firmware-buffer leaks.
